# Web UI, CLI, MCP & ACP

> Part of the [OryaAgent Wiki](Home).

## Web UI: Chainlit UI + Next.js

### Chainlit UI

`app/ui/chainlit_app.py` is a **pure `httpx` client** of the FastAPI API — it never builds or drives a graph.

- **Endpoint**: `ORYA_API_URL` (default `http://127.0.0.1:8000`); **port**: `CHAINLIT_PORT` (default `8001`).
- **Settings UI**: pick provider/model/system-prompt overrides (`ORYA_UI_SETTINGS_PATH`).
- **Folder picker**: open a workspace from the chat via `GET /workspace/browse`; the picker folds into a confirmation card after selection.
- **Interrupt UI**: approve / deny / always buttons on permission dialogs; multiple interrupts in one batch loop until the run is no longer interrupted.
- **Session UI**: sidebar, new/switch session, history, degraded in-memory fallback when Postgres is unavailable.
- **Local commands**: `/learn`, `/memory [stats|compact]` and `/skills [activate|deactivate|info]`.

### Next.js Web UI

- **Source**: `app/web/nextjs` (Next.js 14 + React 18 + TypeScript + Tailwind; Node.js >= 18).
- **Served routes**: FastAPI mounts the Next.js helper router under `/web/*` (`/web/`, `/web/sessions`, `/web/settings`, `/web/api/*`, WebSocket `/web/ws/{session_id}`); the static Next.js app can also run standalone with `npm run dev` inside `app/web/nextjs`.
- **Screens/components**: chat interface, session sidebar with search/filter, settings panel, tool-call visualization (collapsible JSON tree), memory list/edit/delete + import/export, branch manager, skills browser, hooks audit view, `admin/experiments` A/B page.
- **Streaming**: WebSocket manager + SSE-compatible REST routes for token and tool events (`B-11`…`B-20`).
- **Separate port variable**: `ORYA_NEXTJS_PORT` (default 3000) is reserved for the Next.js frontend.

### Slash commands

Both UIs resolve preset commands through the server — `GET /slash/commands` feeds autocomplete; clients send only the command text. All eight presets are ordinary chat turns, so tool calls still pass the normal permission policy:

| Command | Effect |
| --- | --- |
| `/review [path\|diff]` | Findings with severity, missing tests and security issues |
| `/explain [path\|symbol]` | Structured explanation via `read` + LSP |
| `/audit` | Dependency vulnerability report (`pkg audit`) |
| `/plan [task]` | Plan only (cheap tier, no tool execution) |
| `/compare [a b]` | File/ref comparison via `git diff` |
| `/check [focus]` | Diagnostics + focused test run |
| `/history [n]` | Commit summary via `git log` |
| `/component [name]` | Scaffold via the existing `write` tool (permission-gated) |

Local commands handled by the clients before a chat turn: `/learn`, `/memory`, `/skills`.

## CLI

`orya` is the console entry point (`orya --help`):

| Command | Effect |
| --- | --- |
| `orya --sandbox …` | Global flag: sets `ORYA_SANDBOX_ENABLED=1` for the process |
| `orya import --from opencode\|continue\|aider\|cline` | Ingest provider config from another agent into local YAML |
| `orya db migrate` | Apply pending Alembic migrations |
| `orya db downgrade <rev>` | Roll back to a revision (e.g. `base`) |
| `orya db current` | Print the current database revision |
| `orya auth token --user <sub> [--ttl <s>]` | Mint a Bearer JWT |
| `orya config show` | Redacted effective settings with per-field source |
| `orya config check [--fix]` | Validate prod guardrails (exit 1 on violations) |
| `orya batch run --input prompts.yml --output results.jsonl` | Async batch benchmark over HTTP |
| `orya batch compare --current results.jsonl --baseline main/results.jsonl` | Diff two benchmark runs |
| `orya backup create\|list\|verify\|restore\|prune\|archive\|s3-prune` | Backup & DR operations (see below); `restore` refuses live overwrite without `--force` |
| `orya acp` | Run the Agent Client Protocol server over stdio (`P-30`) |

## MCP & ACP

### MCP client v2

- **External servers** — `ORYA_MCP_CONFIG_PATH` (default `~/.orya/mcp.json`, Claude Desktop `mcpServers` format) or `ORYA_MCP_SERVERS` JSON override; set `ORYA_MCP_CLIENT_V2=false` to disable.
- **Tool bridge** — discovered tools are exposed to the graph as `mcp__<server>__<tool>` through `app/mcp/bridge.py`.
- **Hardening (`P-29`)** — OAuth 2.1 loopback PKCE (`ORYA_MCP_OAUTH_*`), `${VAR}` credential indirection, per-tool timeout (`ORYA_MCP_TOOL_TIMEOUT_S`), bounded retry attempts (`ORYA_MCP_CALL_MAX_ATTEMPTS`), circuit breaker (`ORYA_MCP_CIRCUIT_*`), payload and tool-count caps (`ORYA_MCP_MAX_PAYLOAD_BYTES`, `ORYA_MCP_MAX_TOOLS`).
- **Trace propagation** — W3C `traceparent` and MCP trace headers are injected at the boundary (`ORYA_MCP_TRACE_PROPAGATION_ENABLED`); `eval/nightly_mcp_trace_eval.py` checks trace completeness against `eval/datasets/mcp_trace_completeness.jsonl`.
- **OriaHS facade** — `app/mcp/oriahs_mcp.py` exposes the sibling OriaHS REST service over MCP; `app/mcp/judge_mcp.py` exposes the tournament judge; `app/mcp/lsp_mcp.py` and `app/mcp/ukb_mcp.py` expose LSP/UKB facades.

### ACP server

`orya acp` implements the Agent Client Protocol over stdio (`app/acp/`): session lifecycle, prompts, permission callbacks, host capability negotiation and metrics/spans (`acp.session`, `acp.prompt`, `acp.permission`). Logging and trace output are diverted so protocol frames keep stdout exclusively.
