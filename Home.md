# OryaAgent Wiki

**Self-hosted senior Python coding agent with a web UI and long-term memory.** FastAPI + LangGraph + Chainlit + Next.js, 37 LLM providers with 46 aliases, permission-gated tool execution, per-user budgets, hybrid L0/L1/L2 memory and production-grade observability — all in one Docker-Compose-friendly stack.

![OryaAgent demo](https://raw.githubusercontent.com/Reider85/OryaAgent/main/assets/demo.gif)

## Quick navigation

| Page | What it covers |
| --- | --- |
| [Getting Started](Getting-Started) | Requirements, quick start, start/stop scripts, Docker stack, ports, configuration |
| [Architecture](Architecture) | Runtime architecture, agent loop, DFC, Tri-Model pipeline, built-in tools |
| [Memory & Providers](Memory-and-Providers) | L0/L1/L2 memory, LLM providers/importers, hooks, skills, branching |
| [Security](Security) | Permissions, auth, rate limits, RLS, injection detection, sandbox, MCP/ACP boundaries |
| [Observability](Observability) | Spans, Langfuse, PII masking, sampler proxy, health, metrics, Grafana |
| [Cost & Performance](Cost-and-Performance) | Budgets, tiered routing, tournament/Best-of-N, caching, prefetch, DFC, batch |
| [API Reference](API-Reference) | Sessions, branches, SSE contract, memory, experiments, migrations, health |
| [Web UI & CLI](Web-UI-and-CLI) | Chainlit UI, Next.js UI, slash commands, CLI, MCP & ACP |
| [Deployment & Operations](Deployment-and-Operations) | Database/migrations, Compose profiles, backups/DR, production checklist, testing |
| [Development](Development) | Project structure, roadmap, contributing, license |
| [ENV.md](ENV) | Every environment variable, provider key, support-service setting and alias |

**Status:** MVP ✅, ALPHA ✅, BETA ✅; PROD 🔄 nearly complete (`P-17` and `P-34` remain open).

---

## About OryaAgent

OryaAgent is a self-hosted, production-minded coding agent:

- **A LangGraph state machine** drives every turn: `symbolic → agent → human → tools → assess → (agent | recover)` with a soft `finalize` path, streaming SSE output, an interrupt-driven permission gate and automatic failure recovery.
- **Hybrid long-term memory** across L0 Markdown files, L1 SQLite FTS5 + optional SQLCipher, L2 OriaHS/Qdrant semantic recall, background compaction, LLM extraction and `/learn`.
- **One declarative LLM seam** covers 37 providers and 46 model aliases — Western, Chinese, aggregators and local servers — configured entirely in YAML.
- **Production-grade safety**: bearer-JWT auth, rate limiting, row-level multi-tenancy, prompt-injection detection, session-log encryption at rest, an OS-level bash sandbox and protected instruction files.
- **Cost control**: per-user daily USD budgets with automatic model degrade, tiered complexity routing, tournament / best-of-N fan-outs, provider-native prompt caching and symbolic shortcuts.
- **Full observability**: OpenTelemetry-style spans exported to Langfuse, five Grafana dashboards, Prometheus metrics, a ClickHouse audit trail and W3C trace propagation through MCP.
- **Two clients**: a Chainlit chat UI and a Next.js web UI, both consuming the same FastAPI API; plus an ACP server for editor integration and an MCP client/server boundary.

MVP, ALPHA and BETA are implemented. PROD is nearly complete: only `P-17` (streaming partial results) and `P-34` (planning/todo + generic subagents) remain unimplemented (see [Roadmap & Phases](Development#roadmap--phases)).

## Feature Tour

### The agent

- **Deterministic state machine** — `symbolic → agent → human → tools → assess → (agent | recover)` plus `finalize`; ordering is enforced by tests.
- **Interrupt-driven permission gate** — destructive tool calls pause the run and wait for `approve | deny | always` from the UI. Batches are all-or-nothing.
- **Failure recovery** — every tool error is triaged; the model is asked for alternative plans (bounded rounds) and recovery tokens are dropped from the streamed reply.
- **Loop guards** — doom-loop detection, caller-supplied `until(state)` conditions and a soft finalize reserve prevent `GraphRecursionError` from reaching the UI.
- **Streaming-first** — turns stream as SSE: `token`, `tool_start`, `tool_progress`, `tool_end`, `interrupt`, `budget`, `done`, `error`.
- **Token-efficient prompts** — cache-first layout: stable sections first, dynamic git/memory blocks last; DFC HOT context is appended to the cacheable prefix.

### Tools

The tool modules cover 35 built-in tools in capability groups: the six core file/shell tools (`read`, `write`, `edit`, `bash`, `grep`, `glob`), file operations (`list`, `find`, `delete`, `mkdir`, `move`, `copy`, `chmod`), `git`, `pkg`, ten LSP tools, OriaHS indexing/search tools, `memory_search`, `ukb_lookup`, `retrieval_orchestrate`, `web_search` and `web_fetch`. External MCP tools are bridged as `mcp__<server>__<tool>`. Every path is validated before I/O; every output is wrapped as untrusted content and scanned for prompt injection. See [Built-in Tools](Architecture#built-in-tools).

### Memory

L0 uses six Markdown files with per-file byte budgets and atomic appends (`O_APPEND` + `fsync` under a lock); L1 is a SQLite FTS5 store (optional SQLCipher) with a memory outbox; L2 is OriaHS/Qdrant semantic recall. Background compaction is archive-first, `/learn` turns notes into structured records, a batch extractor pulls facts from recent turns and `memory_search` merges lexical + semantic hits. See [Long-term Memory](Memory-and-Providers#long-term-memory).

### Providers

37 providers across four tiers — Western (Anthropic, OpenAI, Google, xAI), Chinese (DeepSeek, Qwen, GLM/Z.AI, MiMo, Kimi, Baichuan…), aggregators (OpenRouter, Together, Groq, SiliconFlow…) and local (Ollama, LM Studio, vLLM, llama.cpp…). Adding an OpenAI-compatible provider is YAML-only. Import your existing config from opencode, continue, aider or cline with one command. See [LLM Providers](Memory-and-Providers#llm-providers).

### Safety

Bearer-JWT auth, per-user rate limiting, row-level multi-tenancy, strict/permissive/auto permission modes, session-log encryption at rest, prompt-injection detection, path-validated tools, a bash sandbox (bwrap / sandbox-exec / Job Object) and protected instruction files. See [Security](Security#security).

### Observability

One span seam feeds Langfuse (OTLP/HTTP JSON export), the OryaObservability SDK with PII masking, a sampling proxy with an always-keep audit trail, Prometheus metrics and five file-provisioned Grafana dashboards. See [Observability](#observability).

### Cost control

Per-identity daily USD budgets (degrade at 70%, warn at 90%, refuse at 100%), tiered small/large/tournament model routing, cheap best-of-N fan-out under low budgets, tournament + judge-mcp, rerank policy, symbolic shortcuts, DFC and provider-native prompt caching. See [Cost Management](Cost-and-Performance#cost-management) and [Performance](Cost-and-Performance#performance).

### UI

A Chainlit UI on `:8001` and a Next.js UI under `app/web/nextjs` (served through the API's `/web/*` routes or run as a standalone frontend) — session management, provider/model settings, interrupt approval dialogs, folder picker, memory/branch/skills/hooks screens and slash commands (`/review`, `/explain`, `/plan`, `/audit`, `/compare`, `/check`, `/history`, `/component` plus local `/learn`, `/memory`, `/skills`). See [Web UI: Chainlit UI + Next.js](Web-UI-and-CLI#web-ui-chainlit-ui--nextjs).

---
