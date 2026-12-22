# Database, Deployment and Testing

> Part of the [OryaAgent Wiki](Home).

## Database & Migrations

- **Runtime**: asyncpg pool — sessions, session log, memory audit log, experiments, LLM migrations, branches, RLS-scoped tables.
- **Checkpoints**: a separate psycopg pool (`AsyncPostgresSaver`) — loop-bound singleton; checkpoint tables are created by `setup()`, not in `schema.sql`/Alembic.
- **L1 memory**: SQLite FTS5 store at `ORYA_MEMORY_L1_DB` (optional SQLCipher key `ORYA_SQLCIPHER_KEY`) plus outbox table for L2 indexing.
- **Schema**: `app/db/schema.sql` is canonical; Alembic orchestrates migrations (`alembic/versions/NNNN_name.py` wrap `app/db/migrations/NNNN_name.sql`). Current revisions: `0001_init`, `0002_session_log_encryption`, `0003_branch_schema`, `0004_multi_tenant_rls`, `0005_ab_framework`, `0006_llm_migration_framework`.
- **All entry points** funnel through `app/db/migrate.py` (`make db-migrate`, `orya db migrate`, the compose `api` container).
- **SQLAlchemy/Alembic** are imported only by `migrate.py`/`alembic/`; app code stays asyncpg-only.

> **A schema change requires THREE edits**: `schema.sql` + a new migration SQL + an Alembic wrapper. `tests/unit/test_db_schema.py` (SQL drift) and `tests/unit/test_alembic.py` (1:1 wrapper) fail otherwise.

## Deployment

### Docker Compose

Five profiles (see [Starting the full Docker stack](Getting-Started#starting-the-full-docker-stack)). Bare `docker compose up -d` stays postgres+redis only — locked by `tests/unit/test_docker_compose.py`. Set `COMPOSE_PROFILES` in `.env` to add the app and/or observability services. The `app` profile includes `api`, `chainlit`, `oriahs-mcp` and `judge-mcp`; `observability` adds Langfuse v3, ClickHouse, MinIO, Prometheus, Grafana and `sampler-proxy`; `backup` runs wal-g PITR; `lsp-full` is an opt-in language-server sidecar.

### Dockerfiles

- `deploy/Dockerfile` — one image, two commands: `api` → `uvicorn app.main:app` (default) and `chainlit` → `chainlit run app/ui/chainlit_app.py`. Multi-stage build on `ghcr.io/astral-sh/uv:python3.12-bookworm-slim`; installs ripgrep and libpq5; `orya db migrate` runs before uvicorn.
- `deploy/Dockerfile.postgres` — PostgreSQL 16 + wal-g; `deploy/Dockerfile.oriahs-mcp`, `deploy/Dockerfile.judge-mcp`, `deploy/Dockerfile.lsp-full` — MCP/judge and language-server sidecars.

### Backup & DR

`orya backup create|list|verify|restore|prune|archive|s3-prune` writes a checksummed archive (PostgreSQL custom dump + L0/L1 memory + session JSONL) into `ORYA_BACKUP_DIR`; `restore` requires `--force` to overwrite live data. WAL archiving / PITR uses wal-g (`backup` compose profile); Redis uses AOF + RDB on a persistent volume. Off-site archives go to S3/MinIO (`ORYA_BACKUP_S3_ENABLED`). Recovery procedures and RTO/RPO targets: [`../docs/DR.md`](https://github.com/Reider85/OryaAgent/blob/main/docs/DR.md).

### Production checklist

- [ ] `ORYA_ENV=prod` and `orya config check` passes
- [ ] `AUTH_ENABLED=true` + `AUTH_SECRET_KEY` (32-byte hex)
- [ ] `ORYA_RATE_LIMIT_ENABLED=true`
- [ ] `CORS_ORIGINS` non-wildcard
- [ ] `ORYA_SESSION_LOG_ENCRYPTION_ENABLED=true` + key set
- [ ] `ORYA_COST_ROUTER_ENABLED=true` with budget + fallback model
- [ ] `LANGFUSE_HOST` + both keys set (or the sampler proxy in front)
- [ ] `ORYA_LLM_TRACE_ENABLED=true`
- [ ] Postgres / Redis persistence volumes
- [ ] Backups for `~/.orya` — `orya backup create` (see `../docs/DR.md`)
- [ ] `ORYA_BACKUP_S3_ENABLED=true` + `AWS_*` credentials for off-site archive
- [ ] For multi-tenant deployments: `ORYA_RLS_ENABLED=true`, tenant policies and `X-Tenant-ID` at the proxy
- [ ] For external MCP servers: `ORYA_MCP_CONFIG_PATH`/`ORYA_MCP_SERVERS`, `${VAR}` credentials and OAuth settings reviewed

## Testing

| Suite | Path | When |
| --- | --- | --- |
| **unit** | `tests/unit/` (141 test modules) | Always — no infra |
| **integration** | `tests/integration/` (29 modules) | Postgres / live providers / `rg` (conditional self-skip) |
| **e2e** | `tests/e2e/` (9 modules) | Always — fake-model HTTP/UI round trips incl. ACP and production DoD |
| **smoke** | `tests/smoke/` (2 modules) | Always — canonical tasks with a scripted fake model |

```bash
uv run pytest                    # full suite; expect conditional skips without infra
uv run pytest -x                 # fast-fail locally
make lint && make test           # lint gate is ruff check + ruff format --check
make check                       # lint + format + mypy app
```

CI (`.github/workflows/ci.yml`) runs lint + mypy (non-blocking), Python 3.11/3.12 unit/e2e/smoke with coverage, Postgres/Redis integration tests, and a `pip-audit` security gate. `tests/unit/test_readme.py`, `test_pages_site.py` and `test_docker_compose.py` keep documentation, Pages config and Compose structure in sync.
