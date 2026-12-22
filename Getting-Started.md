# Getting Started

> Part of the [OryaAgent Wiki](Home).

## Requirements

- **Python 3.11+** (3.12 is the repo venv; 3.13/3.14 supported — pin with `uv python pin 3.12` if langchain compatibility complains).
- **[uv](https://docs.astral.sh/uv/)** for dependency management.
- **Docker & Docker Compose** (for PostgreSQL 16 and Redis 8).
- **ripgrep** binary on `PATH` (a hard dependency of the `grep`/`glob` tools).
- **Node.js 18+** only for the optional Next.js UI in `app/web/nextjs`. Python tooling is enough for the API, Chainlit UI and MCP/ACP servers.

## Quick Start

```bash
git clone https://github.com/Reider85/OryaAgent.git
cd OryaAgent
uv sync                                    # install deps (Python 3.12 venv)
docker compose up -d                       # postgres + redis (stateful infra only)
make dev                                   # FastAPI on :8000 (--reload)
make ui                                    # Chainlit UI on :8001 (separate terminal)
curl http://localhost:8000/health          # → {"status":"ok", ...}
```

Open **http://localhost:8001**, create a session, start a turn.

Your first real turn needs an API key — copy `.env.example` to `.env` and set `ORYA_LLM_API_KEY` (or use a local Ollama / LM Studio server, see [ENV.md](ENV)).

---

## Starting and stopping the project

There are three ways to run OryaAgent: **Make targets** (two terminals, best for development), the **one-command start scripts** (everything up in one shot) and the **full Docker stack**. All of them are described below, together with how to stop each one.

### Quick start with Make

Two terminals — the API with hot reload and the UI:

```bash
# terminal 1 — FastAPI on :8000
docker compose up -d        # postgres + redis
make dev

# terminal 2 — Chainlit UI on :8001
make ui
```

Stop with `Ctrl+C` in each terminal; bring the infra down with `make db-down` or `docker compose down`.

### One-command start

The start scripts bring up the whole stack and wait for each component to be healthy:

```bash
scripts/start.sh                                            # Linux / macOS / Git Bash
powershell -ExecutionPolicy Bypass -File scripts\start.ps1  # native Windows
```

What `start.sh` does, in order:

1. Checks that ports 8000 (API) and 8001 (UI) are free.
2. `uv sync` — installs dependencies (skip with `--skip-sync`).
3. Starts the Docker daemon if it is down (Docker Desktop / `systemctl start docker`; waits up to 120 s; disable with `--no-docker-start`).
4. `docker compose up -d postgres redis` and waits for `pg_isready`. Busy default ports that you did not explicitly configure are automatically moved to a free port from `+3` and recorded in `logs/runtime.env`; an explicitly configured busy port fails fast with the owning process named.
5. `orya db migrate` — applies pending Alembic migrations (idempotent).
6. Starts uvicorn in the background → `logs/api.log` + `logs/api.pid`, waits for `GET /health`.
7. Starts the oriahs-mcp facade on `:8765` (best-effort) → `logs/mcp.log` + `logs/mcp.pid`.
8. Starts Chainlit in the background → `logs/ui.log` + `logs/ui.pid`, waits for `:8001`.

Flags (PowerShell spellings in parentheses):

| Flag | Effect |
| --- | --- |
| `--skip-sync` (`-SkipSync`) | Skip `uv sync` (deps already installed) |
| `--reload` (`-Reload`) | Run uvicorn with `--reload` |
| `--stack` (`-Stack`) | Start the full containerized stack (app + observability) instead of local processes; `uv sync`, migrations and PID files are skipped — the `api` container runs `orya db migrate` itself |
| `--no-docker-start` (`-NoDockerStart`) | Never try to auto-start a down Docker daemon |

### Starting the full Docker stack

Profile-driven Docker Compose (recommended for a server):

| Profile | Services |
| --- | --- |
| *(default)* | `postgres` (16) · `redis` (8, `allkeys-lru`) |
| `app` | `api` · `chainlit` · `oriahs-mcp` · `judge-mcp` |
| `observability` | `langfuse` · `langfuse-worker` · `clickhouse` · `minio` · `prometheus` · `grafana` · `sampler-proxy` · init jobs |
| `backup` | `backup-worker` (daily wal-g base backups) |
| `lsp-full` | optional language-server toolchain sidecar |

```bash
# 1. stateful infra only (the default Quick Start)
docker compose up -d

# 2. full app stack
echo "COMPOSE_PROFILES=app" >> .env
docker compose up -d --build

# 3. full app + observability
echo "COMPOSE_PROFILES=app,observability" >> .env
docker compose up -d --build
# API:        http://localhost:8000
# UI:         http://localhost:8001
# Langfuse:   http://localhost:3000
# Prometheus: http://localhost:9090
# Grafana:    http://localhost:3001
# sampler:    http://localhost:4321/sampler/status

# 4. optional language-server sidecar (never part of the default stack)
make stack-lsp
```

The `api` container runs `orya db migrate` before `uvicorn`; every service has a health check and `restart: unless-stopped`.

### Pre-built Docker images

```bash
docker pull ghcr.io/reider85/orya-agent:latest
docker run --rm -p 8000:8000 -p 8001:8001 ghcr.io/reider85/orya-agent:latest

# a specific version
docker pull ghcr.io/reider85/orya-agent:v7.0.0
```

### Make targets

| Target | Effect |
| --- | --- |
| `make dev` | FastAPI dev server on `:8000` (`--reload`, selector event loop) |
| `make ui` | Chainlit UI on `:8001` |
| `make setup` / `make install` | `uv sync` + hints |
| `make test` | `uv run pytest` (~60 s; infra-dependent tests self-skip) |
| `make lint` / `make format` | Ruff check + format gate |
| `make check` | `check-lint` + `check-format` + `check-type` |
| `make db-up` / `make db-down` | postgres container up / `docker compose down` |
| `make db-migrate` / `make db-current` / `make db-downgrade REV=base` | Alembic upgrade head / current revision / rollback |
| `make redis-up` / `make redis-down` | redis container up / stop |
| `make stack-up` / `make stack-down` | full compose stack (infra + app + observability) |
| `make stack-infra` | postgres + redis only |
| `make stack-app` | api + chainlit only (requires infra) |
| `make stack-obs` | observability only (requires infra + app) |
| `make stack-lsp` | optional `lsp-full` language-server sidecar |
| `make stack-backup` | wal-g PITR stack (postgres with WAL archiving) |
| `make backup` | `orya backup create` (see [Backup & DR](Deployment-and-Operations#backup--dr)) |
| `make backup-list` / `make backup-verify ID=…` / `make backup-restore ID=…` / `make backup-prune` / `make backup-archive` / `make backup-s3-prune` | Backup & DR subcommands |

### Stopping

**Stop everything started by the one-command script** (local processes **and** the whole container stack):

```bash
scripts/stop.sh            # Linux / macOS / Git Bash
powershell -ExecutionPolicy Bypass -File scripts\stop.ps1   # native Windows
```

`stop.sh` / `stop.ps1` will:

1. Kill the API, UI and oriahs-mcp processes by their PID files (`logs/api.pid`, `logs/ui.pid`, `logs/mcp.pid`) — on Windows via `taskkill /T` (covers the uvicorn reloader and chainlit children), on POSIX via `TERM` with a `KILL` follow-up.
2. Run `docker compose down` for **all** compose projects holding the target ports (8000/8001/8765) — including projects started from other directories — then `docker stop` any container still holding a port.
3. Sweep leftover `python`/`uv`/`chainlit`/`node` listeners on 8000/8001/8765.
4. Remove stale `start.*.lock` and PID files and verify the ports are actually free.

The `logs/` directory and `logs/runtime.env` (the port memory) are kept. Flags: `--skip-docker` (`-SkipDocker`) stops only the local API/UI processes and leaves containers running.

**Stop the stack the Make way:**

```bash
make stack-down      # whole stack: infra + app + observability (volumes kept)
# or step by step
docker compose down  # infra containers
```

**Stop the dev-mode processes** — `Ctrl+C` in the `make dev` / `make ui` terminals, then `make db-down` for the containers.

### Logs and health checks

| What | Where |
| --- | --- |
| API log | `logs/api.log` (+ `logs/api.err.log`) |
| UI log | `logs/ui.log` (+ `logs/ui.err.log`) |
| oriahs-mcp log | `logs/mcp.log` (+ `logs/mcp.err.log`) |
| Actual ports used | `logs/runtime.env` |
| Liveness | `curl http://localhost:8000/health` |
| Readiness | `GET /health/ready` |
| Observability status | `GET /health/observability` |
| Sampler proxy | `GET /health/sampler-proxy` |
| Local runners / hybrid mode | `GET /health/local-runners`, `GET /health/hybrid-mode` |
| Prometheus metrics | `GET /metrics` |
| Tool cache stats | `GET /tools/cache-stats` |
| Interactive API docs | `http://localhost:8000/docs` |

---

## Configuration

**Precedence**: environment variables → `.env` in the working directory → `~/.orya/config.yaml` (a ~10-field YAML fallback) → defaults. Copy `.env.example` to `.env` for a commented template.

👉 **The complete, grouped reference for every environment variable lives in [ENV.md](ENV).**

Quick inspection and validation:

```bash
orya config show     # redacted effective settings with per-field source
orya config check    # validates the prod guardrails (exit 1 on violations)
```

The most common knobs:

| Variable | Purpose |
| --- | --- |
| `ORYA_LLM_PROVIDER` / `ORYA_LLM_MODEL` / `ORYA_LLM_API_KEY` | Default provider + model + key |
| `ORYA_DATABASE_URL` / `ORYA_REDIS_URL` | Postgres / Redis DSNs |
| `ORYA_PERMISSION_POLICY` | `strict` / `permissive` / `auto` |
| `ORYA_MEMORY_DIR` | Where the six memory files live |
| `ORYA_ENV` | `dev` (default) / `prod` (fail-fast guardrails) |
