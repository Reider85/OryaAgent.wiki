# Memory, Providers, Hooks, Skills & Branching

> Part of the [OryaAgent Wiki](Home).

## Long-term Memory

Memory is layered: **L0** Markdown is the durable, human-editable source; **L1** is a SQLite FTS5 store with an outbox; **L2** is optional semantic recall through OriaHS/Qdrant. LLM extraction and compaction feed the layers without blocking turns.

### L0 — the six Markdown files

| File | Budget (bytes) | Purpose |
| --- | --- | --- |
| `PROJECT.md` | 8 192 | Project context (mission / stack) |
| `LEARNED.md` | 4 096 | Things the agent learned |
| `PREFERENCES.md` | 2 048 | User preferences |
| `FACTS.md` | 2 048 | Hard facts about the codebase |
| `DECISIONS.md` | 2 048 | Short ADR-style decisions |
| `MEMORY_INDEX.md` | 8 192 | L1/L2 index placeholder |

### L1 / L2 and background work

- **`MDStore`** — `append` / `read` / `read_all` / `mtime` / `stats` / `compact_if_needed` / `rewrite`. Atomic appends: one `os.write` into `O_APPEND` + `fsync` under a per-file lock; `fcntl.flock` where available. Rewrites are locked read-modify-write ending in `tmp` + `fsync` + `os.replace`. Never open the MD files directly — use `get_md_store()`.
- **L1 SQLiteStore** (`B-21`) — `FTS5` lexical memory in `ORYA_MEMORY_L1_DB` (optional SQLCipher via `ORYA_SQLCIPHER_KEY`), with a memory outbox and drain worker (`ORYA_MEMORY_L2_INDEX_ENABLED`, `ORYA_MEMORY_L2_DRAIN_INTERVAL_SECONDS`).
- **L2 semantic recall** (`P-18`) — OriaHS/Qdrant collection `ORYA_MEMORY_SEARCH_COLLECTION` (default `agent_memory`, 1024-dim cosine); embeddings come from `ORYA_MEMORY_EMBEDDING_URL` when set. `memory_search` merges L1 lexical and L2 semantic hits with `ORYA_MEMORY_SEARCH_LEXICAL_WEIGHT` / `ORYA_MEMORY_SEARCH_SEMANTIC_WEIGHT`.
- **Background Compactor** — runs on the FastAPI lifespan (`ORYA_MEMORY_COMPACT_INTERVAL_SECONDS`, `0` disables). Strategy: partition raw blocks (headers and free text are always kept), **append candidates to `memory/archive/{stem}_{UTCdate}.md` first**, then rewrite the file under the lock. A failed pass never kills the loop.
- **Memory extractor** (`B-22`) — batch LLM worker (`ORYA_LLM_MEMORY_EXTRACTOR_MODEL`, `ORYA_MEMORY_EXTRACTOR_BATCH_SIZE`, `ORYA_MEMORY_EXTRACTOR_INTERVAL_MINUTES`, `ORYA_MEMORY_EXTRACTOR_CONFIDENCE_THRESHOLD`) extracts facts from recent turns and feeds L1/outbox.
- **`/learn`** — turns a free-form note (or a successful tool-call sequence) into structured `MemoryItem` records appended to the right L0 file. Explicit user commands (`/learn`, `/memory/*`, `/skills`) never interrupt the permission flow.
- **Offline evaluation** (`P-19`) — `eval/nightly_agent_learn_eval.py` computes `learn_reuse_rate` over the dataset in `eval/datasets/agent_learn_quality.jsonl` using `ORYA_LEARN_EVAL_SNAPSHOT` / `ORYA_LEARN_EVAL_WINDOW_DAYS`.

### Memory endpoints

| Method | Path | Effect |
| --- | --- | --- |
| `GET` | `/sessions/{id}/memory` | Concatenated L0 content for the session UI |
| `GET` | `/memory/stats` · `/sessions/{id}/memory/stats` | Per-file size, mtime, line/token counts, last compaction |
| `POST` | `/memory/compact` · `/sessions/{id}/memory/compact` | Force a compaction pass |
| `GET` | `/memory/{session_id}/stats` | L1 memory statistics |
| `POST` | `/memory/{session_id}/remember` | Add a structured memory with optional expiry |
| `DELETE` | `/memory/{session_id}/forget/{memory_id}` | Forget one memory |
| `POST` | `/memory/{session_id}/search` | FTS5 search over a session memory |
| `GET` | `/memory/{session_id}/list` | Paginated session memories |
| `POST` | `/memory/{session_id}/export` · `/import` | JSON export / import |
| `POST` | `/learn` · `/sessions/{id}/learn` | Append structured learnings |

## LLM Providers

`app/core/llm/factory.py :: get_llm(provider, model)` is the **single** place a chat model is constructed. Everything else is declarative YAML:

| File | Purpose |
| --- | --- |
| `providers.yaml` | 37 provider entries: adapter (`anthropic` / `openai` / `google_genai` / `openai_compat`), base URL, env var for the key, default model, tier |
| `models.yaml` | 46 stable aliases mapped to `(provider, model_id, context_window, supports_tools, supports_streaming, suggests)` |
| `capabilities.yaml` | Per-model capability matrix; reasoning models without reliable tool-calling are detected and fail-fast with a `suggests:` replacement |
| `pricing.yaml` | Per-token USD pricing; consumed by the cost tracker and cost spans |

Provider API keys are listed in [ENV.md](ENV#provider-api-keys).

### Four provider tiers (37 entries)

| Tier | Providers |
| --- | --- |
| **Western (4)** | Anthropic · OpenAI · Google Gemini · xAI Grok |
| **Chinese (15)** | DeepSeek · Qwen · GLM / Z.AI (Zhipu + Z.AI) · Xiaomi MiMo · Moonshot / Kimi · Baichuan · Minimax · StepFun · Yi · iFlytek · SenseNova · ByteDance Doubao · Tencent Hunyuan · Baidu ERNIE |
| **Aggregator (10)** | OpenRouter · Together · Groq · Fireworks · SiliconFlow · NVIDIA NIM · Cerebras · SambaNova · OpenCode Zen · OpenCode Go |
| **Local (8)** | Ollama · LM Studio · vLLM · llama.cpp · TGI · LocalAI · Jan · GPT4All |

### Importers

```bash
orya import --from opencode   # opencode.json
orya import --from continue   # ~/.continue/config.json
orya import --from aider      # .aider.conf.yml
orya import --from cline      # VS Code Cline settings
```

Each importer prints found providers, the chosen default and the missing env vars you need to activate.

### LLM HTTP API

All LLM endpoints are mounted under `/llm`:

| Method | Path | Effect |
| --- | --- | --- |
| `GET` | `/llm/providers` | All providers from `providers.yaml` |
| `GET` | `/llm/models` | All aliases from `models.yaml` |
| `GET` | `/llm/models/remote/{provider}` | Live `GET /v1/models` from the provider |
| `GET` | `/llm/health/{provider}` | Probe the provider health path |

## Hooks, Skills & Branching

- **Hooks** (`app/hooks/`, `B-04/B-05`, `P-02/P-04`) — pre/post-tool hooks including auto-format and auto-lint per language (Java/checkstyle, Rust/clippy, Go/govet, JS/ESLint, Prettier/rustfmt/google-java-format), cache invalidation, debounced reindexing after `write`/`edit`, and index cleanup after `bash rm`. Execution audit lives in `app/core/hooks_audit.py` and `app/hooks/` with UI/API under `/hooks` and `/api/hooks` (see wiring note below).
- **Skills** (`app/skills/`, `B-06/B-07`, `B-30`) — declarative tool bundles: `code-review`, `frontend-tsx`, `go-mod`, `java-maven`, `javascript-node`, `rust-cargo`. Browse/activate through the Chainlit `/skills` command, the `/skills/*` API and the Next.js skills pages.
- **Branching** (`app/core/branch_manager.py`, `branch_merger.py`, `B-09/B-10/B-18`) — fork a session at any turn, list/inspect/delete branches, and merge tool-call/message sequences. Endpoints live under `/sessions/{id}/fork`, `/branches`, `/branches/{branch_id}` and `/merge`; the UI is under `/ui/branches`.
- **Language capability layer** (`B-30`) — `app/core/language/capability_layer.py` maps Java, Rust, Go, JavaScript and frontend tasks to language-specific toolchains, LSP servers and hooks.

> **Current wiring note:** the `app/api/capability.py` and `app/api/hooks.py` routers exist, but `app/main.py` does not mount them yet; the hooks UI and sqlite-store audit routes are mounted. The behavior above describes the implemented modules and tests; unmounted routes are called out explicitly rather than presented as live endpoints.
