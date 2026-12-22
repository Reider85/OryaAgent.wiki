# Cost Management and Performance

> Part of the [OryaAgent Wiki](Home).

## Cost Management

Per-identity daily USD budgets with graceful degradation:

```
   turn requested ──► resolve_turn_model(identity, alias, tier=…)
                         │
                         ▼
           ┌─────────────────────────────┐
           │ spend_usd_today(identity)   │
           └────────────┬────────────────┘
                        │
  < 70 %  ─────────────┼──────────────► requested alias
  70–90 % ─────────────┼──────────────► fallback alias  (silent)
  90 –100% ────────────┼──────────────► fallback + budget SSE warning
  ≥ 100 % ─────────────┼──────────────► 429 Budget Exhausted
```

Kill-switch: `ORYA_COST_ROUTER_ENABLED`. Settings: `ORYA_COST_BUDGET_DEFAULT_USD`, `ORYA_COST_ROUTER_FALLBACK_MODEL`, `ORYA_COST_BACKEND`. A `budget` SSE frame tells the UI about every degrade.

**Tiered routing** (`A-18`) adds complexity-based selection on top: `small` → cheap alias, `large` (default) → full alias, `tournament` → parallel fan-out. The tier picks the model; the budget can only *lower* it to `small` at 90% (or block at 100%). Tier aliases come from `ORYA_TIERED_ROUTER_*_MODEL` / `tiered_router.models` YAML.

**Tournament / best-of-N** (`P-23`/`P-26`) — when a turn is marked `tournament`, N executors run in parallel at different temperatures and a judge model (optionally through `judge-mcp` at `ORYA_JUDGE_MCP_URL`) picks the winner; when the remaining budget is small, the cheaper best-of-N fan-out (same model, deterministic criteria match) runs instead. Both degrade to a single executor when the estimated cost is over the cap (`ORYA_TOURNAMENT_MAX_COST_USD` / `ORYA_BEST_OF_N_BUDGET_THRESHOLD_USD`).

**Cost tracking** — `TracedChatModel` prices every call from `pricing.yaml` with `price_usd()` and records the identity-scoped daily total; the `/metrics` counter `orya_llm_cost_usd_total{model}` is identity-independent and emitted even when the cost router is off. `ORYA_COST_BACKEND=auto|memory|redis` selects the counter store; per-tenant policies can override daily budgets and allowed models.

## Performance

- **Prompt caching** — the stable system-prompt prefix is cached provider-natively (Anthropic `cache_control`, OpenAI automatic, Gemini context-caching); hit rate is exposed as `orya_prompt_cache_hit_rate`. `ORYA_LLM_PROMPT_CACHE_ENABLED` is the kill-switch.
- **Context epochs** — the prefix cache is invalidated per epoch; changing the prompt version, tools or memory files bumps the epoch (`orya_context_epoch_total{reason}`).
- **Connection pool** — per-provider keepalive clients (warm TCP+TLS), async health checks, `tcp.pool_hit` / `tcp.connect_duration_ms` span attributes, pool metrics.
- **Speculative prefetch** — partial model tool-call chunks warm the read cache before the tool node asks (detached, bounded, silent on failure).
- **Predictive planner** — a small background model predicts the next prompt and pre-warms LSP/memory hints into the DFC Heat Cache above a confidence threshold, with a DPO feedback loop (`ORYA_PREDICTIVE_*`).
- **Concurrent tester** — AST-aware validation of partial candidate diffs while the executor streams; an early fail stops the executor within 100 ms (`ORYA_CONCURRENT_TESTER_*`).
- **Symbolic shortcut** (`P-21`) — deterministic rename/format/organize-imports/extract-variable intents bypass the executor LLM; an LLM-mini fallback classifier handles ambiguous cases.
- **Rerank policy** (`P-25`) — skips rerank for short/identifier queries, uses a fallback chain when the cross-encoder is unavailable and caches decisions in an LRU; L0 memory updates invalidate it.
- **DFC** — five-layer context (HEAT/HOT/WARM/COLD/ICE) with background WARM→COLD compaction and per-executor snapshots.
- **Batch pipeline** (`P-20`) — `prompts.yml → results.jsonl` through `BatchRunner` + `BenchmarkComparator` (API + `orya batch` CLI). `ORYA_BATCH_ENABLED` gates the endpoints/CLI.
- **GitHub Actions hybrid runner** — optional monitor and routing between GitHub-hosted and local runners, with monthly minute budgets and health checks (`ORYA_GITHUB_ACTIONS_*`, `ORYA_LOCAL_RUNNERS_ENABLED`).
