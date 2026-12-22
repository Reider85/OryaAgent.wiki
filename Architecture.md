# Architecture and Agent Runtime

> Part of the [OryaAgent Wiki](Home).

## Architecture

```
                  ┌──────────────────────┐   ┌──────────────────────┐
                  │    Chainlit UI       │   │   Next.js Web UI     │
                  │ app/ui/chainlit_app  │   │ app/web/nextjs       │
                  │ HTTP + SSE client    │   │ /web/* + WebSocket   │
                  └──────────┬───────────┘   └──────────┬───────────┘
                             │ HTTP/SSE                 │ HTTP/WS
                             ▼                          ▼
   ┌──────────────────────────────────────────────────────────────────────┐
   │                           FastAPI app                                │
   │                         app/main.py (8000)                           │
   │  middleware: auth · rate-limit · CORS · X-Request-ID                 │
   │  routers: llm · sessions · learn · memory · metrics · skills ·       │
   │           workspace · health · batch · experiments · migrations ·    │
   │           sqlite-store · web sessions · Next.js · UI routers         │
   │  lifespan: cache · rate-limit · cost-store · Langfuse · SDK ·        │
   │            MCP v2 · OriaHS · L1 outbox · compaction · projection ·  │
   │            connection-pool · predictive-planner · local runners      │
   └───────────────┬──────────────────────────────┬───────────────────────┘
                   ▼                              ▼
   ┌──────────────────────────────┐   ┌──────────────────────────────────┐
   │ LangGraph build_graph         │   │ LLM seam (app/core/llm)           │
   │ symbolic → agent → human →    │   │ factory.get_llm()                 │
   │ tools → assess → agent|recover│   │ cost / tiered routers             │
   │            └─ finalize        │   │ prompt cache · connection pool    │
   │ DFC hot assembly · ACP/MCP    │   │ YAML: providers / models /        │
   │                               │   │ capabilities / pricing            │
   └───────┬───────────────┬───────┘   └──────────────┬───────────────────┘
           ▼               ▼                          ▼
   ┌──────────────┐  ┌──────────────┐   ┌──────────────────────────────┐
   │ Tools (35 +  │  │ Permissions  │   │ Observability seam            │
   │ MCP bridge)  │  │ Policy       │   │ spans → Langfuse / SDK /      │
   │ file/git/pkg │  │ interrupt()  │   │ sampler-proxy → ClickHouse    │
   │ LSP/OriaHS/  │  │ resume()     │   │ Prometheus / Grafana / PII    │
   │ web/memory   │  └──────────────┘   └──────────────────────────────┘
   └──────┬───────┘
          ▼
   ┌──────────────────────────────────────────────────────────────────────┐
   │ Memory: L0 MDStore (6 files) → L1 SQLite FTS5/SQLCipher + outbox →   │
   │ L2 OriaHS/Qdrant · Compactor · MemoryExtractor · /learn · DFC        │
   └──────────────────────────────────────────────────────────────────────┘
          ▼
   ┌──────────────────────────────────────────────────────────────────────┐
   │ Persistence: asyncpg (app tables) · psycopg (LangGraph checkpoints)  │
   │ Redis (cache/rate-limit/cost/outbox) · SQLite L1 · Alembic            │
   └──────────────────────────────────────────────────────────────────────┘
```

**Dependency direction matters (enforced by tests):**

- `app/core/llm/` — the **only** place `langchain_anthropic` / `langchain_openai` may be imported.
- `app/core/graph.py` — `build_graph(tools, model, checkpointer, policy, *, system_prompt_fn, trim_fn, until=None)`; must not import `prompt.py` / `context.py` (they are injected callables — cacheable-prefix ordering depends on it).
- `app/core/tools.py` — `get_tools(session_id=None)` is the single registry seam. `tests/integration/test_tools_integration.py` declares the intended 35-tool order; the current `get_tools()` list contains 27 tools (see [Built-in Tools](#built-in-tools) for the wiring note).
- `app/core/permissions.py` — precedence `deny → session allowlist → allowlist → mode`; fail-closed.
- `app/core/memory/` — `MDStore` is the only entry point for the six L0 MD files; L1/L2 layers sit behind the same seam.
- `app/db/` — only `migrate.py` + `alembic/` may import SQLAlchemy/Alembic; app code stays asyncpg-only.

## The Agent Loop

`app/core/graph.py :: build_graph(...)` assembles a LangGraph state machine with seven nodes:

```
   START → symbolic → (agent | human | finalize)
                     agent → human → tools → assess → (agent | recover)
                     recover → human          finalize → END
```

- **`symbolic`** — P-21 deterministic-intent shortcut (rename / format / organize-imports / extract-variable); can bypass the executor LLM and route straight to the relevant LSP tool.
- **`agent`** — invokes the model (selected by the cost router between turns). Streams tokens back to the SSE channel.
- **`human`** — consumes `PermissionPolicy.check()`; turns `ask` decisions into `interrupt()` pauses. The UI answers with `resume_command("approve" | "deny" | "always")` (the last whitelists the tool for the session).
- **`tools`** — runs the batch. A cache hit returns `ToolMessage(metadata={"from_cache": True})`; long tools emit `tool_progress` events.
- **`assess`** — triages tool results. Success → back to `agent`; error → `recover`.
- **`recover`** — asks the model for alternative plans (bounded by `ORYA_RECOVERY_MAX_ROUNDS` / `ORYA_RECOVERY_VARIANTS`). Recover-node tokens are **dropped from the streamed reply** so the user only sees the final answer.
- **`finalize`** — soft stop for doom loops, caller-supplied `until(state)` conditions and the recursion backstop: answers pending tool calls with refusal ToolMessages, binds the model with `tool_choice="none"` and returns a text-only answer plus `stop_reason` (`doom_loop` / `recursion_guard` / `condition`).

**Batch semantics** — if any call in one AI message is refused (by a rule or by the user), the whole batch is refused. Providers require exactly one `ToolMessage` per tool-call id; partial execution would desync the conversation history.

**Loop guards** — a repeated tool call with identical arguments is a doom loop (`ORYA_DOOM_LOOP_THRESHOLD`, default 3): the permission gate asks the user (or `ORYA_DOOM_LOOP_ACTION=finalize` stops immediately). `build_graph(..., until=...)` adds a caller-supplied stop condition for planners. The recursion limit (`ORYA_RECURSION_LIMIT`, default 100) is only an emergency backstop; `ORYA_AGENT_SOFT_STOP_ENABLED` turns it into a normal text answer.

## Dynamic Fast Context (DFC)

`app/core/dfc/` implements the BETA context manager behind `TriModelPipeline` and the DFC-aware system-prompt builder:

| Layer | Role |
| --- | --- |
| **HEAT** | Predicted next context (`HeatCache`, TTL/LRU, warmed by the predictive planner) |
| **HOT** | Active per-turn context (default cap 8,000 tokens), promoted from tool/retrieval output |
| **WARM** | Recent cross-turn context (default cap 32,000 tokens), LRU-evicted into COLD |
| **COLD** | `CompactSummary` records produced by the background compactor |
| **ICE** | External context reachable through UKB (LSP + memory namespaces) |

`DFC.assemble_hot(plan)` combines the cacheable prompt prefix with the current HOT entries and prefetch hints; `snapshot()` gives each tournament / best-of-N executor an isolated copy; `BackgroundCompactor` moves the oldest WARM entries to COLD without blocking the turn. HEAT/WARM can be persisted to Redis with a one-hour TTL. Metrics include `orya_dfc_hot_size_tokens`, `orya_dfc_warm_size_tokens`, `orya_dfc_cold_size`, compaction counters and heat-cache hits/misses.

## Tri-Model Pipeline

`app/core/workflow/tri_model.py` compiles a separate LangGraph subgraph for complex turns:

```
symbolic → plan → execute → test → (done | replan → execute)
                   └─ optional concurrent partial-diff tester
                   └─ tournament tier → P-23 fan-out / P-26 Best-of-N
```

- **Plan** chooses steps, acceptance criteria, prefetch hints and tier (`small | large | tournament`).
- **Execute** streams the executor response and tool calls, using a DFC snapshot for context isolation.
- **Test** verifies the result against the criteria; `P-24` can run a concurrent tester against partial diffs and abort the executor early when a high-confidence failure is detected.
- **Replan** is bounded by `ORYA_TOURNAMENT_MAX_REPLANS`; tournament mode (`P-23`) fans out N executors + judge, while low-budget turns use the cheaper Best-of-N mode (`P-26`).
- **Symbolic shortcut** (`P-21`) bypasses the executor LLM for the four deterministic intents defined in `SYMBOLIC_PATTERNS`.

## Built-in Tools

All tools live in `app/tools/`, are async, take `Annotated[str, "..."]` params, raise `ToolException` on failure and use shared seams for path validation, subprocesses and ripgrep.

**Active registry (`get_tools()` currently returns 27):**

| Group | Tools |
| --- | --- |
| Core file/shell | `read`, `write`, `edit`, `bash`, `grep`, `glob` |
| OriaHS / codebase | `oriahs_health`, `oriahs_search`, `oriahs_index`, `oriahs_wait_index`, `oriahs_delete`, `reindex_codebase`, `code_chunker` |
| LSP | `lsp_hover`, `lsp_definition`, `lsp_references`, `lsp_symbol_search`, `lsp_rename`, `lsp_diagnostics`, `lsp_code_action`, `lsp_format`, `lsp_organize_imports`, `lsp_call_hierarchy` |
| Retrieval / web | `ukb_lookup`, `retrieval_orchestrate`, `web_search`, `web_fetch` |

Additional tool modules exist and are covered by tests but are **not yet added to the current `get_tools()` list** (the integration test expects them in the 35-tool registry): `list`, `find`, `delete`, `mkdir`, `move`, `copy`, `chmod`, `git`, `pkg`, and `memory_search`. External MCP tools are appended by `app/mcp/bridge.py` as `mcp__<server>__<tool>` when `ORYA_MCP_CLIENT_V2` is enabled.

| Tool class | Permission / caching notes |
| --- | --- |
| `read` / `grep` / `glob` / `list` / `find` | read-only tools may use the tool-result cache; `validate_path()` runs before I/O |
| `write` / `edit` / file-ops / `bash` / `git` / `pkg` | destructive or mutating tools require the permission gate; writes are atomic and invalidate relevant caches |
| OriaHS tools | semantic search/index/delete/wait/reindex and tree-sitter chunking; update cache + `doc_id` mappings |
| LSP tools | 10 JSON-RPC-backed operations across 19 language configurations; missing server degrades to read+grep |
| `web_search` / `web_fetch` | injection-scanned, SSRF-guarded, cached (15 minutes for fetch); host allowlist in `ORYA_WEB_FETCH_ALLOWLIST` |
| `pkg` | npm/pip/uv/cargo/go command matrix with trusted-source allowlists and model-supplied URL rejection |

**Untrusted-output handling** — every user-visible file/shell output goes through `wrap_untrusted()` / `detect_injection()` in `app/core/security.py`.

**Adding or wiring a tool** — create/re-export `app/tools/<name>.py`, add it to `get_tools()` in the registry order, update `EXPECTED_NAMES`/`EXPECTED_REQUIRED_ARGS` in `tests/integration/test_tools_integration.py`, add unit tests and update the permission allowlist where relevant.
