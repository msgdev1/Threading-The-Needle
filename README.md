# Threading The Needle — plugin marketplace

Claude Code plugin marketplace containing a single plugin: `threading-the-needle`.

## Install

```
/plugin marketplace add msgdev1/Threading-The-Needle
/plugin install threading-the-needle
```

Restart your Claude Code session after install so the skill loads.

## What it does

Turns your Claude Code session into an **Opus 4.7 manager** that:

- Decomposes a 24–48 hour workload into waves of parallel work
- Dispatches per-wave briefs to 3 Sonnet 4.6 worker streams (A, B, C)
- Enforces pre-wave `CONTRACT.md` with verbatim TypeScript interface declarations
- Runs structural smoke-checks (typecheck + empty-wiring detection) after every wave
- Tracks cost via per-stream `COST.md` telemetry, aggregated into `state.json`
- Self-continues across waves via subagent completion notifications or `ScheduleWakeup`
- Supports live restructuring mid-run and `/clear` discipline for token economy

Two execution modes:
- **`subagent`** (default) — workers spawn as background subagents, single window for user
- **`windows`** (fallback) — workers run in separate Claude Code windows, resilient to session death

## Invoke

Phrase-triggered. Say any of:

> "thread the needle", "threading the needle", "spin up streams", "open work streams",
> "start parallel work", "set up multi-stream", "split this across streams",
> "run streams A B C"

or describe a 24–48 hour workload you want decomposed and parallelized.

## Validated configuration

Evaluated 2026-05-10 (S2 vs S3, Hebrew RTL grocery list web app):
- **Manager:** Opus 4.7
- **Workers:** Sonnet 4.6 ×3
- Haiku fanout was evaluated and found net-negative — see `evals/S3-haiku-fanout-findings.md`

## License

MIT
