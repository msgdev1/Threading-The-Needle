# threading-the-needle

Coordinates parallel multi-stream development across 3 Sonnet worker sessions managed by an Opus session, over wave-based 24–48 hour workloads.

## Install

```
/plugin marketplace add msgdev1/Threading-The-Needle
/plugin install threading-the-needle
```

## Invoke

Phrase-triggered — say "thread the needle", "threading the needle", "spin up streams", or describe a workload you want parallelized across 3 streams.

## Model configuration (fixed)

- **Manager:** Opus 4.7 (your current session)
- **Workers:** Sonnet 4.6 ×3 (spawned as subagents or separate windows)

## How it works

1. Manager decomposes workload into 5–6 waves, writes `manager/plan.md`
2. Before each wave: writes `waves/wave-N/CONTRACT.md` (output paths + TypeScript interfaces)
3. Dispatches 3 briefs; workers produce outputs to staging paths
4. Wave review: validates contracts, runs typecheck smoke-check, aggregates `COST.md` rows into `state.json:cost_tracker`
5. On pass: merges staging → live tree, writes next wave; on fail: dispatches rework brief

## Templates

`templates/` contains skeletons for every coordination artifact:
`brief.md`, `state.json`, `cost-md.md`, `inbox.md`, `ownership.md`, `review.md`, and mode-specific worker/manager prompts.

## Evals

`evals/S3-haiku-fanout-findings.md` — findings from the 2026-05-10 S2 vs S3 eval (Opus+Sonnet vs Opus+Sonnet+Haiku fanout). Haiku fanout was net-negative; conditions for revisiting are documented.

## License

MIT
