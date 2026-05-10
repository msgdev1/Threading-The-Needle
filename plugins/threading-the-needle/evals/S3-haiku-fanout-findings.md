# S3 Haiku Fanout Eval Findings

**Eval date:** 2026-05-10
**Workload:** Hebrew (RTL) household grocery list web app — React 18 + Vite + TS + Zustand. 6 waves, identical plan across both scenarios.

## Configuration compared

| | Scenario 2 (S2) | Scenario 3 (S3) |
|---|---|---|
| Manager | Opus 4.7 | Opus 4.7 |
| Workers | Sonnet 4.6 ×3 | Sonnet 4.6 ×3 |
| Fanout | None | Each Sonnet spawned 3 Haiku 4.5 in-session |

## KPI results

| KPI | S2 | S3 | Winner |
|---|---|---|---|
| Functionality (25-item grader) | **25/25 (100%)** | 24/25 (96%) | **S2** |
| Design quality (50-pt rubric) | **46/50 (92%)** | 43/50 (86%) | **S2** |
| Wall-clock runtime | 2h38m | **2h25m** (−8%) | S3 |
| Actual cost | **$8.71** | $10.95 (+26%) | **S2** |
| Manager-reported cost | $8.71 | $4.18 (2.6× wrong) | — |
| Rework cycles | 2 | 2 | tie |
| Hard escalations | 0 | 0 | tie |

**S2 won 4 of 5 KPIs. S3's only win was wall-clock runtime (−8%).**

## Why Haiku fanout cost MORE despite the cheaper model

S3 was designed to push grunt work to Haiku ($1/$5 per M tokens) for a cost win. It backfired:

**1. Fanout multiplied input volume 3×.**
Each Sonnet brief fanned out to 3 parallel Haiku subagents. Each Haiku had to ingest its own full copy of: the brief content, OWNERSHIP.md, ROLE.md, cited files. Result: ~3× the input-token volume per wave compared to a single Sonnet worker reading the same material once.

**2. Per-spawn overhead compounded.**
Each Haiku spawn carries its own startup context. 54 Haiku invocations × ~50k tokens each ≈ 2.67M total Haiku tokens. Scenario 2's Sonnet workers ran ~18 invocations × ~50k each ≈ 870k Sonnet tokens.

**3. Token-volume breakdown:**

| Layer | S2 tokens | S2 cost | S3 tokens | S3 cost |
|---|---|---|---|---|
| Opus (manager) | 459k (395k in / 64k out) | $2.57 | 230k (150k in / 80k out) | $2.75 |
| Sonnet (workers) | 874k (665k in / 209k out) | $5.13 | 180k (120k in / 60k out) | $1.26 |
| Haiku (fanout) | — | — | 2,668k (~1.6M in / ~1.1M out) | $6.94 |
| **Total** | | **$8.71** | | **$10.95** |

Haiku is ~3× cheaper per output token ($5 vs $15 per M), but the fanout produced ~3× the volume — savings washed out, plus overhead pushed S3 $2.24 above S2.

## Cost telemetry gap (critical finding)

S3's manager self-reported `total_cost_usd ≈ $4.18` in its notes. Actual: **$10.95**. The gap: 2.6×.

**Root cause:** Opus manager had no direct visibility into Haiku token usage. Haiku subagents were spawned BY Sonnet workers, two layers below the manager. Sonnet workers logged Haiku totals to `streams/X/SCRATCHPAD.md`, but the manager's tally missed them entirely.

This is what drove the §12a COST.md protocol — workers now write explicit token estimates before STATUS=done, and the manager aggregates them during wave review. The protocol makes nested-spawn costs visible without requiring runtime telemetry hooks.

## Quality degradation from fanout

**Color drift (kit.json vs tokens.css):** S3's `controls/button.md` specified `#10B981` (from the design-kit spec) while `tokens.css` used `#3A7D44` (from the token file). Haiku sub-workers produced specs disconnected from the kit's color decisions — loss of fidelity across fanout layers. S2's Sonnet workers maintained consistency.

**Prose contract drift (wave-3, wave-4 rework):** S3's Stream C Haiku sub-workers struggled to translate prose contract descriptions into correct TypeScript test shapes. The manager broke the pattern in waves 5–6 by inlining verbatim TypeScript interface blocks in briefs (`## EXACT INTERFACE TRUTH`). This is what drove the §3 TypeScript-first contract requirement.

**kit.json completeness:** S3 was missing `tokens_version`, `skills_used`, `generated_date` — likely because Haiku workers produced specs in isolation from the kit context.

## Coordination healing (critical finding)

During the S3 run, the manager had to directly fix stream outputs rather than issuing formal rework briefs — "healing" outside the protocol. Root cause: Haiku sub-workers inferred coordination rules (paths, interfaces, file conventions) from context instead of reading explicit declarations. When inference was wrong, there was no formal channel to correct it at the Haiku layer.

This drove two protocol additions: **pre-wave CONTRACT.md** (Layer 0 in §8) and the **manager hand-patching prohibition** in §6. Healing by hand is now explicitly a protocol violation.

## Wave-by-wave behavior

**S2:**
- W1: PASS (scaffolding + design kit), ~$2.80
- W2: 1 rework (Stream C path error), PASS, ~$1.45
- W3: 1 rework (ItemForm submit handler missing), PASS, ~$1.30
- W4: PASS (multi-user + sync stub), ~$1.00
- W5: PASS (recommendations engine), ~$1.00
- W6: PASS (a11y + RTL polish), ~$1.21

**S3:**
- W1: PASS (design-kit-heavy, 49 min)
- W2: PASS (Haiku fanout accelerated scaffolding, 9 min)
- W3: 1 rework (Stream C test API-shape drift), PASS
- W4: 1 rework (Stream C API-shape drift again), PASS
- W5: PASS (manager added verbatim TS signatures to brief-C, broke drift pattern)
- W6: PASS (a11y + RTL, 12 min)

S3's speed advantage was entirely in scaffolding waves (W1, W2) where Haiku fanout genuinely parallelized file generation. In contract-heavy waves (W3, W4), the speed advantage evaporated and quality degraded.

---

## Conditions under which Haiku fanout may be worth revisiting

Do not reintroduce Haiku fanout without satisfying ALL of the following:

1. **Workload is pure scaffolding or file generation** — no cross-stream API contracts required. If any stream's output is consumed by another stream's tests or implementation, fanout will produce contract drift.
2. **Each Sonnet brief can be cleanly partitioned into ≥3 independent Haiku subtasks**, each ≥1hr of work. Fewer than 3 real subtasks = degenerate fanout (more cost for zero speedup).
3. **All cross-stream interfaces are expressed as verbatim TypeScript** in CONTRACT.md, not prose. Haiku cannot reliably translate prose contracts.
4. **Wall-clock is the primary constraint; cost is secondary** (and user has accepted ~25% cost premium for the parallelism).
5. **Token telemetry is wired** — COST.md protocol is in place so nested Haiku costs are visible to the manager. Never run Haiku fanout with blind cost tracking.
6. **N > 1 eval** — this finding is from a single workload (Hebrew web app). Re-validate on the specific workload shape before committing.
