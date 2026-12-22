# API Reference

> Part of the [OryaAgent Wiki](Home).

## API Reference

All endpoints are mounted under `/`. Health is always public; everything else requires the Bearer header when `AUTH_ENABLED=true`. Interactive docs: `http://localhost:8000/docs`.

### Sessions

| Method | Path | Effect |
| --- | --- | --- |
| `POST` | `/sessions` | Create a session (provider/model overrides, experiment, workspace) |
| `GET` | `/sessions` | List sessions (paginated) |
| `GET` | `/sessions/{id}` | Session metadata + typed messages |
| `PATCH` | `/sessions/{id}` | Update session metadata / open workspace |
| `DELETE` | `/sessions/{id}` | Soft-delete the session |
| `POST` | `/sessions/{id}/messages?stream=true` | Send a turn → JSON or SSE stream |
| `POST` | `/sessions/{id}/resume?stream=true` | Answer an `interrupt` with `approve` / `deny` / `always` → JSON or SSE stream |
| `POST` | `/sessions/{id}/fork` | Fork a branch from a turn |
| `GET` | `/sessions/{id}/branches` · `/branches/{branch_id}` | List / inspect branches |
| `DELETE` | `/sessions/{id}/branches/{branch_id}` | Delete a branch |
| `POST` | `/sessions/{id}/merge` | Merge a branch into the session |
| `POST` | `/sessions/{id}/predict` | Predictive-planner hint for the next prompt |
| `POST` | `/sessions/{id}/experiment/feedback` | Record A/B satisfaction feedback |
| `POST` | `/sessions/{id}/batch/run` · `/batch/run/async` | Run a sync or detached benchmark over a session |
| `GET` | `/batch/status/{job_id}` · `/batch/results/{job_id}` | Poll / download batch results |
| `POST` | `/batch/compare` | Diff two benchmark runs |

### SSE frame contract

```
event: token          data: {"text": "import "}

event: tool_start     data: {"name": "bash", "args": {...}, "span_id": "..."}

event: tool_progress  data: {"tool": "reindex_codebase", "progress": 0.5, "message": "..."}

event: tool_end       data: {"name": "bash", "from_cache": false, "span_id": "..."}

event: interrupt      data: {"calls": [...], "message": "Approve edit?"}

event: budget         data: {"spend_usd": 0.42, "budget_usd": 1.0, "model": "glm-4.5-flash", "degraded": true}

event: done           data: {"turn_id": "...", "status": "ok", "tokens_in": 1234, "tokens_out": 567, "cost_usd": 0.012, "stop_reason": null}

event: error          data: {"message": "...", "code": "..."}
```

`done.status` is `ok` / `interrupted` / `error`; `done.stop_reason` is set by the soft `finalize` node (`doom_loop`, `recursion_guard`, `condition`). `P-17` partial-result labelling is not implemented yet.

### Other groups

| Group | Endpoints |
| --- | --- |
| LLM | `GET /llm/providers` · `/llm/models` · `/llm/models/remote/{provider}` · `/llm/health/{provider}` |
| Memory & Learn | `GET /sessions/{id}/memory` · `/memory/stats` · `POST /memory/compact` · `/learn` · session-scoped `/memory/{id}/*` CRUD/export/import |
| Observability | `GET /health` · `/health/ready` · `/health/observability` · `/health/sampler-proxy` · `/health/local-runners` · `/health/hybrid-mode` · `/metrics` · `/tools/cache-stats` |
| Workspace | `GET /workspace/browse` |
| Slash commands | `GET /slash/commands` |
| Skills | `GET /skills` · `/skills/search` · `/categories` · `/tags` · `/active` · `POST /skills/activate` · `GET /skills/{name}` |
| Hooks & audit | `GET /ui/hooks/*` · `/api/hooks/executions` · `/api/hooks/statistics` (the standalone `/hooks` router is implemented but not mounted in `app/main.py`) |
| Branch UI | `/ui/branches/*` |
| Experiments | `GET/POST /experiments` · `GET /experiments/{id}` · `/experiments/{id}/metrics` · `POST /experiments/{id}/assign` · `POST /sessions/{id}/experiment/feedback` |
| LLM migrations | `GET/POST /llm-migrations` · `GET /llm-migrations/{id}` · `/bucket` · `POST /ramp` · `/rollback` |
| GitHub Actions | `/api/github/actions/usage` · `/budget` · `/runner-selection` · `/all-selections` · `/optimize` · `/status` |
| Web sessions / UI | `/web/api/sessions/*` · `/web/*` Next.js pages + WebSocket `/web/ws/{session_id}` · `/ui/*` legacy UI APIs |
| Batch | `/sessions/{id}/batch/run` · `/batch/status/{job_id}` · `/batch/results/{job_id}` · `/batch/compare` |
| Capability / ACP | `app/api/capability.py` and `app/acp/` are implemented; capability HTTP routes are not mounted in `app/main.py` yet; ACP runs over stdio via `orya acp` |
