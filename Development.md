# Project Structure, Roadmap and Contributing

> Part of the [OryaAgent Wiki](Home).

## Project Structure

```
OryaAgent/
├── app/
│   ├── main.py                  # FastAPI app + `orya` CLI entry point
│   ├── api/                     # routers + middleware (sessions, memory, batch, experiments, health…)
│   ├── acp/                     # Agent Client Protocol server (stdio)
│   ├── batch/                   # BatchRunner, comparator, jobs, loader
│   ├── cli/                     # `orya acp` etc.
│   ├── core/
│   │   ├── agent.py / graph.py  # agent runtime, LangGraph state machine
│   │   ├── prompt.py / context.py / system_prompt_builder.py
│   │   ├── permissions.py / security.py / workspace.py
│   │   ├── auth/                # bearer-JWT, rate limiting
│   │   ├── agents_md/           # AGENTS.md discovery, parsing, references, confinement
│   │   ├── capability/          # per-language capability programs
│   │   ├── dfc/                 # HEAT/HOT/WARM/COLD/ICE context + compactor
│   │   ├── language/            # multi-language capability layer (B-30)
│   │   ├── lsp/                 # LSP bus, 19 language configs, watcher, registry
│   │   ├── memory/              # MDStore, SQLiteStore, outbox, extractor, learn_eval, compactor
│   │   ├── observability/       # spans, Langfuse exporter, SDK bridge, PII
│   │   ├── retrieval/           # RetrievalOrchestrator, heuristics, rerank policy
│   │   ├── tools/               # CapabilityRegistry + triggers
│   │   ├── ukb/                 # Unified Knowledge Bus router/config
│   │   ├── workflow/            # tri-model, tournament, best-of-N, predictive planner, symbolic classifier
│   │   ├── llm/                 # single seam: factory, routers, prompt cache, pool, YAML
│   │   └── db/                  # schema.sql, migrate.py, checkpoints
│   ├── hooks/                   # pre/post-tool hooks + auto-format/lint per language
│   ├── mcp/                     # OriaHS/judge/LSP/UKB MCP servers + MCP v2 client/bridge
│   ├── skills/                  # declarative skill bundles + code-review skill
│   ├── tools/                   # 35 tool modules (file, git, pkg, web, LSP, OriaHS, memory, retrieval…)
│   ├── ui/                      # Chainlit app + legacy UI routers
│   ├── web/                     # Next.js app/static helper, WebSocket manager, memory UI
│   └── db/                      # schema.sql, migrations, checkpoints
├── alembic/                     # 6 versioned migration wrappers
├── deploy/                      # Dockerfiles, prometheus, clickhouse configs
├── grafana/provisioning/        # datasource + 5 dashboard JSONs
├── scripts/                     # start/stop + audit gate
├── tests/                       # unit / integration / e2e / smoke
├── analytics/                   # design docs, roadmaps, ADRs, this guide
├── docs/                        # full-guide mirror, DR.md, topic notes
├── eval/                        # nightly offline eval scripts + datasets
├── ENV.md                       # environment-variable reference
├── docker-compose.yml           # profiles: default, app, observability, backup, lsp-full
├── Makefile
└── pyproject.toml
```

## Roadmap & Phases

| Phase | Status | Tickets |
| --- | --- | --- |
| **MVP** | ✅ done | `M-00` (bootstrap) → `M-28` (failure recovery) + `MVP-POLISH` |
| **ALPHA** | ✅ done | `A-00` auth · `A-01` rate-limit · `A-02` LLM trace · `A-03` perm audit · `A-04` health · `A-05` session-log encryption · `A-06` JSONL span cross-link · `A-07` cache LRU+Redis · `A-08` smoke v2 · `A-09` README v2 · `A-10` compose v2 · `A-11` Alembic · `A-12` Settings v2 + `orya config` · `A-13` CostAwareRouter · `A-14` cost spans · `A-15` Langfuse OTLP · `A-16` OryaObs SDK + PII · `A-17` sampler-proxy · `A-18` TieredModelRouter · `A-19` prompt cache · `A-20` connection pool |
| **BETA (v7)** | ✅ done | `B-00` removed · `B-01` OriaHS MCP · `B-02` search · `B-03` index · `B-04/B-05` hooks + auto-format · `B-06/B-07` skills + code-review · `B-08` merged into `M-20` · `B-09/B-10` fork/merge · `B-11`…`B-20` Next.js UI + memory/branch/skills/hooks screens · `B-21` SQLite L1 + outbox · `B-22` memory extractor · `B-23` memory CRUD/export/import · `B-24` DFC · `B-25` Tri-Model · `B-26` LSP-native · `B-27` UKB · `B-28` RetrievalOrchestrator · `B-29` CapabilityRegistry · `B-30` multi-language capabilities |
| **PROD (v7)** | 🔄 in progress | `P-00`…`P-16` OriaHS/RLS/A-B/sandbox/epoch/migration/shadow/chaos/DR/Grafana/prefetch done · `P-17` **streaming partial results — not implemented** · `P-18` memory_search · `P-19` W3C/MCP tracing + `/learn` offline-eval · `P-20`…`P-26` batch/symbolic/predictive/tournament/concurrent-tester/rerank/best-of-N done · `P-27` AGENTS.md · `P-28/P-29` MCP client + hardening · `P-30` ACP · `P-31/P-32` LSP transport + expansion · `P-33` web tools · `P-34` **planning/todo + generic subagents — not implemented** · `P-35`…`P-38` file-ops/git/pkg/slash commands done |

Known source-wiring gaps are called out in [Built-in Tools](Architecture#built-in-tools) and [Hooks, Skills & Branching](Memory-and-Providers#hooks-skills--branching): the tool modules and router files exist, but a few registry/mount entries are still missing from `get_tools()`/`app/main.py`.

Design docs live in `analytics/` (architecture, roadmaps, backlogs per phase) plus ADRs in `analytics/adr/` and `analytics/orya-architect2/adr/`.

## Contributing

- **Conventions**: module docstrings open with the ticket id; commits follow `<ticket>: <summary> (...)`.
- **Tools**: `@tool` + async + `Annotated[str, "..."]` params; blocking work via `asyncio.to_thread`; failures raise `ToolException` (chain with `from exc`).
- **Windows**: the agent tool shell is PowerShell 5.1 (no `&&`; use `; if ($?) { ... }`).
- **Ruff**: line-length 88, double quotes, isort on; fix with `make format`.
- **External binary deps**: `rg` (ripgrep) on PATH.

See [`CONTRIBUTING.md`](https://github.com/Reider85/OryaAgent/blob/main/CONTRIBUTING.md) for the long-form guide and `AGENTS.md` for agent-pair-programming conventions.

## License

[MIT](https://github.com/Reider85/OryaAgent/blob/main/LICENSE) © OryaAgent Team.

OryaAgent integrates with (but does not bundle) the sibling `OryaObservability` SDK for advanced PII masking and the sampler proxy; that integration is opt-in via `uv pip install -e ../OryaObservability`.
