# Security

> Part of the [OryaAgent Wiki](Home).

## Security

### Permission policy

```
ToolCall → deny-list          → DENY   (always, wins over everything)
         → session allowlist  → ALLOW  ("always" answer this session)
         → allow-list         → ALLOW  (bypasses the mode)
         → mode               → strict:     ask on write/edit/bash
                               permissive:  ask on bash with rm/mv/sudo
                               otherwise    ALLOW
```

- **Modes**: `strict` (default), `permissive`, `auto` (sandbox-only). Per-user overrides via `~/.orya/permissions.yml`.
- **Fail-closed**: no checkpointer ⇒ `ask` = `deny`; unknown resume answer = `deny`; a mixed approve/refuse batch is wholly refused.
- **Protected files** — changing `AGENTS.md` / `AGENT.md` / `CLAUDE.md` always requires explicit confirmation; "always" does not grant a persistent bypass.
- **AGENTS.md loader** (`P-27`) — discovers workspace/global instructions, parses frontmatter, expands bounded `@file` references and trusted `` !`shell` `` substitutions, and injects the result into the system prompt via `ORYA_AGENTS_MD_*` settings.
- **Tool-level guards** — `pkg` rejects model-supplied index/registry URLs and runs only allowlisted commands; `git` validates subcommands/flags; file operations check paths, protected files and chmod rules; `web_fetch` enforces the host allowlist/SSRF guard.

### Auth

Bearer-JWT middleware on all non-public endpoints (`/health` and `AUTH_PUBLIC_PATHS` stay public).

```bash
# server-side
AUTH_ENABLED=true AUTH_SECRET_KEY=$(openssl rand -hex 32)

# mint a token — raw JWT to stdout
orya auth token --user alice --ttl 3600

# use it
curl -H "Authorization: Bearer $TOKEN" http://localhost:8000/sessions

# without it → 401
```

`ORYA_ENV=prod` refuses to boot unless auth, rate limiting and a non-wildcard CORS list are configured.

### Rate limiting

Redis-backed, per-identity RPM + a separate tighter `/learn` RPM; kill-switch `ORYA_RATE_LIMIT_ENABLED` (default off — zero-cost startup). `ORYA_TRUSTED_CLIENTS` exempts selected users/IPs.

### Multi-tenancy (RLS)

`ORYA_RLS_ENABLED=true` enables row-level security on all app tables: requests send `X-Tenant-ID: <uuid>`; a missing header uses the default tenant, an invalid UUID gets 400. Rate-limit buckets, daily budgets and allowed model aliases are tenant-scoped; per-tenant overrides come from `ORYA_TENANT_POLICIES` or the `tenants:` block in `~/.orya/config.yaml`.

```bash
curl -H "X-Tenant-ID: 11111111-1111-1111-1111-111111111111" \
     -H "Authorization: Bearer $TOKEN" http://localhost:8000/sessions
```

### Untrusted output & injection detection

- **`wrap_untrusted(text)`** — wraps file/shell/web output for the model.
- **`detect_injection(text)`** — flags prompt-injection attempts; a hit stamps `security.incident=true` on the span (always-keep in the sampler proxy).
- **`validate_path(path)`** — every FS tool calls this before any I/O. Allowed roots: `cwd`, `~/.orya`, `settings.memory_dir`.

### Session-log encryption at rest

`ORYA_SESSION_LOG_ENCRYPTION_ENABLED=true` + a ≥ 16-char key (32 bytes recommended) encrypts `messages.content` / `messages.tool_calls` with pgcrypto. The background projection worker polls every `ORYA_SESSION_LOG_PROJECTION_INTERVAL_S` seconds (default 30; `0` disables).

### Bash sandbox

`ORYA_SANDBOX_ENABLED=true` isolates bash commands: bwrap on Linux, `sandbox-exec` on macOS, a Job Object on Windows (memory/process/CPU limits, kill-on-close). Egress is forced through a filtering proxy with a domain allowlist (empty = network denied). Credential paths still require approval in `auto` mode; the deny-list is always enforced.

### MCP and ACP boundaries

- **MCP client v2** (`P-28`/`P-29`) — connects to external MCP servers from `~/.orya/mcp.json` or `ORYA_MCP_SERVERS`; credentials are resolved from `${VAR}` placeholders, never inline. Supports OAuth 2.1 loopback PKCE, per-server circuit breakers, bounded retries/timeouts/payload sizes and W3C `traceparent` propagation.
- **OriaHS MCP facade** — the sibling `oriahs-mcp` service exposes OriaHS over HTTP/JSON-RPC; trace headers are propagated across the boundary (`P-19`).
- **ACP server** (`P-30`) — `orya acp` serves the Agent Client Protocol over stdio for editor hosts; protocol frames own stdout while logging/tracing stay on their dedicated sinks (`app/acp/`).
