# Changelog

## 1.0.0 — 2026-05-10

Initial release.

- Opus 4.7 manager + Sonnet 4.6 workers (fixed, validated configuration)
- Pre-wave CONTRACT.md with verbatim TypeScript interface declarations (§8 Layer 0)
- TypeScript-first cross-stream contracts — no prose (§3)
- Wave-review structural smoke-check: contract resolution + typecheck + empty-wiring detection (§6 step 4b)
- COST.md telemetry protocol: per-stream token estimates, manager aggregation into state.json (§12a)
- /clear discipline at wave boundaries with no performance tradeoff (§15)
- Live restructuring: update future waves mid-run without restart (§16)
- Manager hand-patching prohibition — rework brief is the only valid correction path (§6)
- Haiku fanout removed — evaluated 2026-05-10 (S3), found net-negative; archived in evals/
- Both execution modes: subagent (default) and windows (fallback for unattended runs)
- schema_version 4 state.json with cost_tracker and cost_ceiling_usd fields
