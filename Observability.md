# Observability

> Part of the [OryaAgent Wiki](Home).

## Observability

A layered span pipeline on the `emit_span` seam:

```
TracedChatModel ─┐
PermissionPolicy ─┤── emit_span() ── buffer ──► Langfuse exporter
MDStore          ─┤                              (OTLP/HTTP JSON, gen_ai.*)
agent_obs bridge ─┘                                      │
                                                         ▼
                                              sampler proxy
                                              cost.over_budget, security.incident
                                                         │
                              ┌──────────────────────────┤
                              ▼                          ▼
                      Langfuse (ClickHouse)    Prometheus + ClickHouse audit
```

### Spans emitted

| Span | Key attributes |
| --- | --- |
| `llm.call` | `gen_ai.*`, `cost.input_tokens`, `cost.output_tokens`, `cost.usd`, cache/pool attributes |
| `agent.loop` / `agent.execute` / `agent.symbolic_shortcut` / `agent.tournament` / `agent.best_of_n` | turn id, model alias, tier, degraded flags |
| `tool.call` / `tool.web_fetch` / `tool.web_search` / `tool.pkg` / `tool.sandbox` | tool name, args (PII-masked), `from_cache`, safety attributes |
| `memory.write` / `memory.read` / `memory.search` / `memory.add` / `memory.delete` | file/session, bytes, hit counts (PII-masked) |
| `agent.permission` / `permission.audit` | tool, decision (`allow`/`ask`/`deny`), reason |
| `mcp.call` / `mcp.initialize` / `ukb.lookup` / `lsp.call` | server/tool, propagated trace headers, latency |
| `batch.run` / `retrieval.*` / `predictive_planner.*` / `dfc.*` | feature-specific counters, strategy, compaction/heat metrics |
| `acp.session` / `acp.prompt` / `acp.permission` | ACP protocol session and permission events |

### Tracing wrapper

`TracedChatModel` wraps every model and emits **one `llm.call` span per invocation** with cost attributes (`ORYA_LLM_TRACE_ENABLED=false` returns the raw adapter). The same wrapper accumulates `orya_llm_cost_usd_total{model}` on `/metrics`.

### Langfuse OTLP/HTTP JSON export

A hand-rolled exporter (no `langfuse` SDK dependency). Auto-on when `LANGFUSE_HOST` + `LANGFUSE_PUBLIC_KEY` + `LANGFUSE_SECRET_KEY` are set: span batches are POSTed to `{LANGFUSE_HOST}/api/public/otel/v1/traces` with Basic auth. Fail-open to `LANGFUSE_DIRECT_URL` when the sampler proxy is unreachable. Kill-switch: `ORYA_LANGFUSE_EXPORT_ENABLED`.

### PII masking

Opt-in via the sibling OryaObservability SDK. When its `PIIDetector` is available, span content is masked; **fail-closed** to `[REDACTED:guardrail_unavailable]` without it. Kill-switches: `ORYA_AGENT_OBS_ENABLED`, `ORYA_AGENT_OBS_GUARDRAIL_ENABLED`.

### Sampler proxy

A sidecar that fronts Langfuse and decides which traces to keep: `cost.over_budget=true` at 90% budget and `security.incident=true` on injection are always kept. The audit sink is `observability.audit_events_hot` in ClickHouse; `GET /sampler/status` and `GET /metrics` expose its state.

### Health endpoints

| Method | Path | Returns |
| --- | --- | --- |
| `GET` | `/health` | `{"status":"ok", ...}` + component probes |
| `GET` | `/health/ready` | Readiness probe for databases/caches/integrations |
| `GET` | `/health/observability` | Langfuse exporter + SDK + sampler-proxy status |
| `GET` | `/health/sampler-proxy` | `GET /sampler/status` proxied |
| `GET` | `/health/local-runners` | Local-runner availability and health |
| `GET` | `/health/hybrid-mode` | GitHub Actions / local runner routing state |

### Metrics

`GET /metrics` exposes spend (`orya_llm_cost_usd_total`), router switches, span throughput and error rates (`orya_agent_spans_total`, `orya_agent_span_duration_ms_*`), cache hits/misses/evictions, pool health, tournament and best-of-N outcomes, predictive-planner accuracy and more. Per-tool cache stats: `GET /tools/cache-stats`.

### Grafana dashboards

The `observability` profile starts Grafana on `:3001` (default login `admin`/`admin` — override it). Datasources and dashboards are **file-provisioned only** from `grafana/provisioning/` — no manual import:

- `orya-throughput` — LLM/tool/agent span rates, cache lookups, A/B assignments
- `orya-latency` — average/max span duration, shadow-traffic duration
- `orya-cost` — USD/s and cumulative spend per model, budget switches
- `orya-errors` — error spans, export drops, injection warnings, backup failures
- `orya_memory_health` — L0/L1/L2 memory sizes, extraction and `/learn` reuse metrics

Production note: configure Redis `maxmemory-policy allkeys-lru` server-side so the shared cache evicts cleanly.
