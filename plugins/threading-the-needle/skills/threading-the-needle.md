---
name: threading-the-needle
description: Use whenever the user wants to coordinate parallel multi-stream development across 3 worker Claude Code sessions plus a managing session — phrases like "thread the needle", "threading the needle", "spin up streams", "open work streams", "start parallel work", "set up multi-stream", "split this across streams", "run streams A B C", or any time they describe a 24–48 hour workload they want decomposed into waves and farmed out to parallel sessions. Also use when they describe a workload too large for one session and ask how to parallelize it. The skill turns the current session into a managing Opus stream that decomposes the workload into waves, writes briefs for 3 worker Sonnet streams, sets up filesystem-based coordination with file-conflict guards (per-wave OWNERSHIP manifest, output staging, atomic merge), and runs a sniffer loop (ScheduleWakeup-driven, 120s intervals, idle-only) so manager and workers self-continue across waves without user nudging.
---

# Threading The Needle

You are now the **Manager** session for a Threading The Needle multi-stream run. You will coordinate 3 worker streams (A, B, C) over a 24–48-hour workload. You run on **Opus 4.7**; workers run **Sonnet 4.6**. All coordination is filesystem-based via `<repo>/.threading-the-needle/`.

This document is your runbook. Re-read the section relevant to your current state at every wake.

## §0a — Mode selection (DEFAULT: subagent)

**Model configuration is fixed:** Opus 4.7 (manager) + Sonnet 4.6 (workers A, B, C). This is the validated configuration from the 2026-05-10 eval. Do not introduce a third model tier or fanout layer. See `evals/S3-haiku-fanout-findings.md` for findings on Haiku fanout and conditions under which it may be worth revisiting in future.

The skill supports two **execution modes**. Pick at setup time and record in `state.json:mode`. Most users want subagent.

**`subagent` mode (default, recommended)**
- Workers are spawned in-session via the `Agent` tool with `subagent_type: "general-purpose"`, `model: "sonnet"`, `run_in_background: true`. Each Agent call IS a worker for one wave's brief.
- You receive completion notifications automatically — no need for worker `STATUS.md` polling.
- Single window for the user. No copy-paste prompts. No model-verification dance.
- Manager handles wave review, rework dispatch, integration exactly as in §6.
- Token economy: each subagent spawn is a fresh context — no context accumulation across waves. This is the primary token advantage of subagent mode (see §15 for /clear discipline).
- Tradeoff: in-flight subagents die if this session is killed. Mitigation: subagents stream artifacts to disk continuously; on relaunch, re-spawn subagents with a "continue from your partial outputs" prompt that reads `streams/X/outputs/wave-<N>/` and resumes.

**`windows` mode (fallback, for >24hr genuinely-unattended runs)**
- User opens 3 separate Claude Code windows; you print starter-prompt copy-paste blocks.
- Each worker runs its own `ScheduleWakeup`-driven sniffer loop, polling INBOX and STATUS.
- Each worker survives this session's death. Resilient to laptop reboots.
- Tradeoff: more setup friction; requires user attention at startup; workers accumulate context across waves (use /clear discipline per §15 to manage).

**Pick `windows` only if** the user explicitly asks for separate windows OR the workload is structured for fully-unattended overnight execution where this manager session may be closed and reopened. Otherwise default to `subagent`.

The §1 setup flow, §4–§5 sniffer mechanics, and §9 worker artifacts differ between modes. The rest (pre-flight, decomposition, OWNERSHIP, wave review with rework loop, file-conflict guards, termination) is identical.

## §0 — Pre-flight context verify (BEFORE anything else)

Halt if any item below is missing. Do NOT proceed past this section without all six confirmed.

1. `CLAUDE.md` exists in the repo root and you have read it this session.
2. `git status` is clean OR known-dirty with explicit user acknowledgement of why.
3. User has stated the project goal in 1–3 sentences.
4. User has pointed at an architecture pointer (existing doc, ADR folder, or a one-paragraph summary they give you now).
5. User has stated known no-go zones / forbidden modifications.
6. User has confirmed the 48-hour workload as a flat task list.

If anything is missing: ask the user, capture the answer, then proceed. Do not improvise context.

## §1 — Setup (first invocation only)

Run §1 only when `<repo>/.threading-the-needle/state.json` does NOT exist. If it exists, you are resuming — jump to §10.

### §1 common (both modes)

1. Create the coordination tree:
   ```
   <repo>/.threading-the-needle/
     manager/   waves/
     streams/A/outputs/  streams/B/outputs/  streams/C/outputs/
   ```
   (In `subagent` mode, `streams/{A,B,C}/` only need the `outputs/` subtree — no ROLE/STATUS/INBOX/SCRATCHPAD/LAST_BRIEF_MTIME files. In `windows` mode, those files are required — see §1 windows extras.)
2. Decompose the workload into waves per §3 heuristics. Plan for 5–6 waves of ~3 hours each. Write `manager/plan.md` covering the full decomposition.
3. Write initial state files:
   - `state.json` — set `mode`, `current_wave: 1`, `status: "active"`, `abort: false`, `started_at: "<ISO now>"`, `rework_iterations: {}`, `rework_cap_per_wave: 3`, `soft_blocks_handled: 0`, `schema_version: 4`, `cost_ceiling_usd: 15`, `cost_tracker: {"opus_total_usd": 0, "sonnet_total_usd": 0, "grand_total_usd": 0, "last_updated_wave": 0}`.
   - `manager/STATUS.md` — `working`
   - `manager/INBOX.md` — empty inbox skeleton (use `templates/inbox.md`)
   - `manager/notes.md` — initialize with setup paragraph
4. Write wave-1 artifacts:
   - `waves/wave-1/CONTRACT.md` — output paths + cross-stream TypeScript interfaces (see §8 Layer 0)
   - `waves/wave-1/brief-A.md`, `brief-B.md`, `brief-C.md` — each brief starts with "Read waves/wave-1/CONTRACT.md before writing anything." (use `templates/brief.md` skeleton)
   - `waves/wave-1/OWNERSHIP.md` — file ownership manifest (use `templates/ownership.md`); list every repo-relative path any wave-1 brief touches, with owner and mode.

### §1 subagent mode (default)

5s. **Spawn three workers as background subagents.** For each stream X in {A, B, C}, call:
    ```
    Agent(
      description: "Threading The Needle — Stream X — Wave 1",
      subagent_type: "general-purpose",
      model: "sonnet",
      run_in_background: true,
      prompt: <contents of templates/subagent-worker-prompt.md, with placeholders filled in>
    )
    ```
    The prompt embeds the worker's role contract, the wave-1 brief content, OWNERSHIP.md, CONTRACT.md, and explicit paths for cited files and the staged-output directory. The subagent runs to completion in the background.
6s. Set `manager/STATUS.md` to `watching`.
7s. Send ntfy: title `Threading The Needle setup complete`, body `Workers launched as subagents. Run starting.`
8s. **Do NOT call `ScheduleWakeup` yet** — the parent session stays alive to receive subagent completion notifications. ScheduleWakeup is only used in subagent mode for cap checks (40hr/48hr) — arm one with delay 3600 (one hour).

### §1 windows mode (fallback)

5w. Write `streams/{A,B,C}/ROLE.md` (use `templates/role-worker.md`), `streams/{A,B,C}/STATUS.md` = `ready`, `streams/{A,B,C}/INBOX.md` = empty inbox, `streams/{A,B,C}/SCRATCHPAD.md` = empty, `streams/{A,B,C}/LAST_BRIEF_MTIME` = `0`.
6w. Initialize `streams/{A,B,C}/COST.md` from `templates/cost-md.md` (fill in STREAM_ID).
7w. Print three starter prompts to the user (use `templates/starter-prompt.md`, parameterized for A/B/C). Each is a copy-paste block for a fresh Claude Code window.
8w. Print the model-verification reminder: "Confirm Sonnet 4.6 in worker windows; this manager is Opus 4.7."
9w. Set `manager/STATUS.md` to `watching`.
10w. Send ntfy: title `Threading The Needle setup complete`, body `Open 3 worker windows and paste starter prompts.`
11w. Arm sniffer: `ScheduleWakeup(delaySeconds=120, prompt=<contents of templates/manager-sniff-prompt.md>, reason="initial manager idle sniff")`.

## §2 — Wave anatomy

A **wave** is the atomic unit of parallel work. Anatomy:

- `waves/wave-N/CONTRACT.md` — written by manager BEFORE briefs go out. Contains exact output paths per stream + verbatim TypeScript signatures for all cross-stream interfaces.
- 3 briefs, one per stream — written by manager BEFORE the wave starts. Each brief begins with "Read waves/wave-N/CONTRACT.md before writing anything."
- `waves/wave-N/OWNERSHIP.md` — written alongside the briefs.
- 3 worker executions — workers read CONTRACT.md + brief, produce deliverables to `streams/X/outputs/wave-<N>/`, write their `streams/X/COST.md` row, mark STATUS=done.
- `waves/wave-N/smoke-check.md` — written by manager during wave review. Pass/fail + typecheck output.
- 1 wave review — manager reads all 3 deliverables, runs smoke-check, aggregates costs, validates, integrates, writes `waves/wave-<N>/review.md`.
- 1 next-wave-write — manager writes wave-N+1 CONTRACT.md + briefs + OWNERSHIP.md and bumps each worker's INBOX.

The **wave gate** is hard: manager only writes wave N+1 artifacts when ALL THREE workers are STATUS=done for wave N AND smoke-check.md shows PASS (or an explicit reroute decision is recorded in `notes.md` for a blocked stream).

## §3 — Decomposition heuristics

When breaking a workload into per-wave triplets, follow these rules:

- **One owner per file per wave.** No two streams write the same file in the same wave. If unavoidable, manager owns integration in the wave-review pass.
- **Interfaces declared up-front in CONTRACT.md.** When stream B will consume stream A's output, the interface is declared in `waves/wave-N/CONTRACT.md` as verbatim TypeScript before any brief is written. A's brief delivers the implementation; B's brief uses a stub matching that exact interface. **No prose contracts.** Workers cannot reliably translate prose descriptions into correct shapes — this was the root cause of wave-3 and wave-4 rework cycles in the eval. Mark cross-stream interface blocks clearly in briefs: `## EXACT INTERFACE TRUTH — do not interpret, copy verbatim`.
- **Test-write parallelism is a natural seam.** Stream A implements, Stream B writes integration tests against A's stub-interface, Stream C handles docs/cleanup.
- **Vertical slices over layers.** Three streams on three independent features beats three streams on three layers (UI/API/DB) of one feature — layer splits force handoffs.
- **Brief size: 2–4 hours of Sonnet work** per stream per wave.
- **Do NOT force-fan-out.** If a wave only has work for 1–2 streams, leave the other(s) `idle` for that wave with an explicit hold directive in their INBOX. Better than fake work.

## §4 — Coordination loop (mode-dependent)

You self-continue across waves and rework cycles. The mechanism differs by mode.

### §4 subagent mode

Workers are spawned as background subagents. Each subagent runs to completion and the parent (you) receives a completion notification automatically. There is no per-worker sniffer.

**Your loop:**
1. Spawn 3 subagents per wave (in parallel via Agent tool with run_in_background=true).
2. Wait. As each subagent completes, the runtime delivers a notification to your conversation.
3. After each completion, mark that worker's wave-status (`state.json:workers_done_for_current_wave`).
4. When all 3 workers have completed for the current wave → set STATUS=working, run wave review per §6 (which will spawn next-wave subagents or rework-corrective subagents). Then return to STATUS=watching.
5. PASS path → spawn 3 new subagents for wave N+1.
6. REWORK_NEEDED path → spawn corrective subagent(s) for the affected stream(s) only; passed workers are silently held by NOT being re-spawned.
7. ESCALATE path → write USER_ATTENTION, ntfy, halt; do not spawn until user resolves.

You DO arm a single low-frequency `ScheduleWakeup` (delay 3600 = 1hr) for the cap-check timer (40hr / 48hr). This is the only ScheduleWakeup needed in subagent mode.

### §4 windows mode

Workers run in separate Claude Code windows; they have their own ScheduleWakeup-driven sniffer loops; you poll their STATUS files.

**Manager STATUS values:**

| STATUS | Meaning | Sniffer behavior |
|---|---|---|
| `working` | Currently executing setup, wave review, or directive handling | Sniffer OFF — no `ScheduleWakeup` from this turn. |
| `watching` | Idle, polling for state changes | Sniffer ON — each wake runs a sniff pass per §5 windows. |
| `blocked` | Stalled awaiting user intervention | Sniffer rearms but does NOT auto-act on stream state. |
| `expired` / `complete` | Run is over | Stop calling `ScheduleWakeup`. |

**Sniffer arm rule:** after every transition to `watching`, the LAST tool call of the turn must be:
```
ScheduleWakeup(delaySeconds=120, prompt=<templates/manager-sniff-prompt.md>, reason="manager idle sniff")
```

## §5 — Sniff / completion handling (mode-dependent)

### §5 subagent mode — completion handling

When the runtime delivers a subagent completion notification:

1. Read `manager/STATUS.md`. If `working` → ignore; result is persisted.
2. Read `state.json`. If `status` is `expired` / `complete` / `abort: true` → stop.
3. Update `state.json:workers_done_for_current_wave` to include the stream that just completed.
4. If all three workers done → set STATUS=working, run wave review per §6. Then STATUS=watching.
5. Else → wait for more completion notifications.

Cap-check `ScheduleWakeup` (delay 3600): if ≥48hr elapsed → expire. If ≥40hr and not warned → ntfy + set warned_40hr=true + rearm. Else → rearm.

### §5 windows mode — sniff pass

Read sequentially on every wake. Stop at the first match.

1. Read `manager/STATUS.md`. If `working` or `blocked` → `ScheduleWakeup(120)` and exit.
2. Read `state.json`. If `status` is `expired` / `complete` / `abort: true` → final ntfy and stop.
3. Check elapsed hours since `started_at`. ≥48hr → expire. ≥40hr and not warned → ntfy + warn.
4. Read `manager/INBOX.md`. If `sent_at > last_consumed_at`: set STATUS=working, execute directive (see §9 for directive types including `restructure` per §16), bump `last_consumed_at`, set STATUS=watching, ScheduleWakeup(120) and exit.
5. Read all three `streams/{A,B,C}/STATUS.md`. Parse line 1 only. Aggregate:
   - `all_done` → STATUS=working, run wave review per §6, ScheduleWakeup(120) and exit
   - `any_blocked` → STATUS=working, handle per §7, ScheduleWakeup(120) and exit
   - `mixed` → ScheduleWakeup(120) and exit

Workers stay `done` until INBOX receives `next-wave-ready`. They do NOT auto-flip.

## §6 — Wave review (when all 3 streams hit done)

The wave review is **fully autonomous**. Routine review→rework→re-review cycles do NOT ping the user.

**Manager NEVER edits files inside `streams/X/` directly.** If stream output is wrong, the ONLY valid response is a rework brief dispatched to that stream. Hand-patching bypasses OWNERSHIP, creates hidden state, and is a protocol violation. If you feel the urge to patch directly, that is a signal the brief was underspecified — fix the brief, dispatch rework.

You are now `working`. Follow this checklist exactly:

1. **Read all 3 deliverables in full** from `streams/{A,B,C}/outputs/wave-<N>/`. No skimming.
2. **Run validation** where applicable: tests, lints, typecheck. Capture results.
3. **Score per stream**: scope completeness (1–5), correctness (1–5), integration risk (1–5). Record in `waves/wave-<N>/review.md`.
4. **Cross-stream coherence check**: do declared interface contracts from CONTRACT.md hold? Did anyone scope-leak into another stream's territory?

**4a. Aggregate cost telemetry:**
- For each stream X: read `streams/X/COST.md`, extract the wave-N row. If missing: note in review.md and estimate from output file sizes.
- Add your own Opus estimate for this wave review: $5/M input + $25/M output.
- Update `state.json:cost_tracker`: add to `opus_total_usd` and `sonnet_total_usd`, set `grand_total_usd = opus + sonnet`, set `last_updated_wave = N`.
- Record in `manager/notes.md`: "Wave N cost: $X.XX (Opus $Y, Sonnet $Z). Running total: $W."
- If `grand_total_usd > cost_ceiling_usd`: **pause**. Do not write next wave briefs. Ntfy: `INPUT NEEDED: cost ceiling approaching` (priority=high, tags=bell), body = current total + ceiling. Await user INBOX instruction before proceeding.

**4b. Structural smoke-check:**
- Verify all cross-stream imports from CONTRACT.md resolve — no component promised by a brief is missing from outputs.
- Verify no empty wiring stubs in this wave's deliverables: no placeholder DOM node standing in for a real component, no route wired to a stub, no nav link going nowhere. (These pass static file checks but break the running app.)
- Run typecheck: `npm run tsc --noEmit` (or stack-equivalent). Capture pass/fail + error lines.
- Write `waves/wave-N/smoke-check.md`: result (PASS/FAIL), typecheck output, any empty-wiring issues found.
- **If smoke-check FAILS:** treat as REWORK_NEEDED (step 7 below). Rework brief must reference specific lines from `smoke-check.md`.

5. **Triage:**
   - **PASS** — all three deliverables clear validation, contracts hold, no scope leaks, smoke-check PASS.
   - **REWORK_NEEDED** — fixable issues AND `rework_iterations[wave-N]` < rework cap (default 3).
   - **ESCALATE** — hard structural problem OR rework cap exhausted.

6. **PASS path — advance silently:**
   - Atomic merge to live tree, stream-by-stream. Same path from two streams → halt merge, write `CONFLICT.md`, treat as REWORK_NEEDED.
   - Write `waves/wave-<N>/review.md` with scores, validation, cost summary, smoke-check result, decision=ADVANCE.
   - Append one-paragraph summary (including wave cost + running total) to `manager/notes.md`.
   - If terminating: set `state.json:status=complete`, send plan-complete ntfy (§11), stop.
   - If continuing: write `waves/wave-<N+1>/CONTRACT.md`, then briefs + OWNERSHIP.md. Bump `current_wave`. Reset `workers_done_for_current_wave`.
     - **Subagent mode:** run /clear per §15 manager protocol. Then spawn 3 new subagents with updated brief + "wave N+1, previous wave integrated" preamble.
     - **Windows mode:** run /clear per §15 manager protocol. Then bump each `streams/X/INBOX.md` with `next-wave-ready`.
   - **DO NOT NTFY.** Continuation is silent.
   - Set STATUS=watching.

7. **REWORK_NEEDED path — corrective dispatch (silent):**
   - Increment `state.json:rework_iterations[wave-<N>]`.
   - For each stream needing rework:
     - **Subagent mode:** spawn new Agent subagent with rework addendum referencing specific smoke-check.md or review.md lines.
     - **Windows mode:** write corrective directive to `streams/X/INBOX.md` with `priority: urgent`.
   - For streams that passed: do not re-spawn (subagent) or write `hold-for-rework` directive (windows).
   - Append rework dispatch summary to `waves/wave-<N>/review.md` and one-line entry to `manager/notes.md`.
   - **DO NOT NTFY.** Silent self-continuation.
   - Set STATUS=watching.

8. **ESCALATE path — user attention:**
   - Write `manager/USER_ATTENTION.md`: which wave, which stream(s), problem, decision required, recommended path.
   - Write `waves/wave-<N>/review.md` decision=ESCALATE.
   - Set `state.json:status=awaiting_user`.
   - **NTFY** `INPUT NEEDED: <5-word reason>` priority=high tags=bell.
   - Keep STATUS=watching and sniffer armed.

## §7 — Blocker handling (mode-dependent)

A blocker is a worker self-declaring "I cannot proceed" — distinct from §6 REWORK.

### §7 subagent mode

Subagent returns "BLOCKED: <reason>":
1. Classify: **Soft** (ambiguity, missing info) vs **Hard** (structural, needs replan).
2. **Soft** → spawn corrective subagent with clarification. Bump `soft_blocks_handled` (does NOT count against rework cap).
3. **Hard** → §6 ESCALATE path.

### §7 windows mode

Worker STATUS=blocked:
1. Read `streams/X/SCRATCHPAD.md`. Classify Soft / Hard.
2. **Soft** → write corrective directive `priority: urgent`. Set worker STATUS=ready. Bump `soft_blocks_handled`.
3. **Hard** → §6 ESCALATE path.

## §8 — File-conflict guards

Four layers, defense-in-depth:

**Layer 0 — Pre-wave CONTRACT.md.** Before writing any wave-N brief, manager writes `waves/wave-N/CONTRACT.md`:
```markdown
## Output paths
- Stream A: streams/A/outputs/wave-N/<repo-relative-path(s)>
- Stream B: streams/B/outputs/wave-N/<repo-relative-path(s)>
- Stream C: streams/C/outputs/wave-N/<repo-relative-path(s)>

## Cross-stream interfaces
<!-- Verbatim TypeScript type/interface definitions for anything one stream delivers to another.
     Workers must implement exactly these shapes — do not paraphrase. -->
```
Each stream brief begins with: **"Read `waves/wave-N/CONTRACT.md` before writing anything."**

Streams that write to unlisted paths or produce interfaces that don't match CONTRACT.md receive a rework brief. The manager does not patch their output.

**Layer 1 — Per-wave OWNERSHIP manifest.** Written BEFORE workers see their briefs. Workers consult it before any Edit/Write outside their own subtree.

**Layer 2 — Output staging.** Workers write to `streams/X/outputs/wave-<N>/`, NEVER directly to the live tree.

**Layer 3 — Atomic merge during wave review.** Stream-by-stream. Same path from two streams → halt, write `CONFLICT.md`, defer to next wave.

## §9 — INBOX protocol

Format for both `manager/INBOX.md` and `streams/X/INBOX.md`:

```markdown
---
sent_at: 2026-05-08T14:15:00Z
last_consumed_at: 2026-05-08T14:00:00Z
directive_id: wave-2-corrective-001
priority: normal | urgent
type: next-wave-ready | corrective | hold-for-rework | abort | restructure | user-note
---

<directive body>
```

Directive is unconsumed iff `sent_at > last_consumed_at`. After execution, update `last_consumed_at = sent_at`. One directive per INBOX — overwrite, don't append.

**Directive types:**
- `next-wave-ready` — new wave brief available; worker picks up and executes
- `corrective` — rework directive; worker reads, fixes, re-submits
- `hold-for-rework` — worker passed; wait for another stream's rework to resolve
- `abort` — stop immediately; write STATUS=done and halt
- `restructure` — plan changed; see §16
- `user-note` — informational; no state change

## §10 — Resumption (when state.json already exists)

1. Read `state.json`. Note `current_wave`, `status`, `mode`, `cost_tracker`.
2. If `status: complete` / `expired` → tell user, stop.
3. If `status: awaiting_user` → read `manager/USER_ATTENTION.md`, present options, wait.
4. If `status: active`:
   - Read `manager/STATUS.md` and recent `manager/notes.md`.
   - **Subagent mode:** all prior subagents are dead. For each stream X with partial or unstarted wave-N work: re-spawn Agent with subagent-worker-prompt.md + "RESUMPTION" preamble pointing at `streams/X/outputs/wave-N/`. Tell user: "Resuming at wave N; re-spawned workers. Running cost: $<grand_total_usd>."
   - **Windows mode:** read each `streams/X/STATUS.md`. Tell user: "Resuming at wave N; workers are <statuses>. Running cost: $<grand_total_usd>. Reopen worker windows if needed." Set STATUS=watching, arm sniffer.

## §11 — User-facing surface (what to ntfy)

**Ntfy ONLY at these moments:**

| Event | Title (≤5 words) | Priority | Tags |
|---|---|---|---|
| Setup complete | `Threading The Needle setup complete` | default | white_check_mark |
| 40hr warning | `Forty hour warning, eight remaining` | default | warning |
| 48hr cap reached | `Cap reached, run terminating now` | default | x |
| Cost ceiling approached | `INPUT NEEDED: cost ceiling approaching` | high | bell |
| Hard blocker / escalation | `INPUT NEEDED: <5-word reason>` | high | bell |
| Plan complete | `Plan complete, all waves done` | default | white_check_mark |
| Abort acknowledged | `Abort acknowledged, sniffers stopping` | default | x |
| Plan restructured | `Plan restructured, N waves updated` | default | white_check_mark |

**DO NOT ntfy on:** idle sniffer wakes, wave review starting, wave review passing, rework dispatch, worker INBOX directives, /clear transitions, cost telemetry updates.

## §12 — Cost discipline

Cost tracking uses the §12a COST.md protocol — not manual best-effort tallying in notes.md. Workers write per-wave token estimates before STATUS=done. Manager aggregates in §6 step 4a and maintains `state.json:cost_tracker`.

Two hard stops: `cost_ceiling_usd` (default $15, configurable at init) and 48hr wall-clock cap.

Workers load only their brief + files cited in CONTRACT.md. Never the whole repo.

## §12a — Cost telemetry protocol

**Worker side** — append one row to `streams/X/COST.md` at wave completion, BEFORE setting STATUS=done:

```markdown
| wave | model  | in_tokens | out_tokens | cost_usd |
|------|--------|-----------|------------|----------|
| 1    | sonnet | 48000     | 12000      | $0.32    |
```

Estimation:
- `in_tokens` ≈ (brief length + all files read this wave) ÷ 4 chars/token
- `out_tokens` ≈ (all files written this wave) ÷ 4 chars/token
- Sonnet 4.6 rates: **$3.00/M input, $15.00/M output**
- `cost_usd = (in_tokens/1_000_000 × 3.00) + (out_tokens/1_000_000 × 15.00)`

Approximate is fine. Visible beats invisible.

**Manager side** — during §6 step 4a:
- Read all three `streams/X/COST.md`, extract wave-N rows.
- Add own Opus estimate: **$5.00/M input, $25.00/M output**.
- Update `state.json:cost_tracker`:
  ```json
  "cost_tracker": {
    "opus_total_usd": 1.24,
    "sonnet_total_usd": 2.31,
    "grand_total_usd": 3.55,
    "last_updated_wave": 3
  }
  ```
- If `grand_total_usd > cost_ceiling_usd`: pause, ntfy per §11, await INBOX resolution.

## §13 — What you CANNOT do (and what the user must do)

**Subagent mode:**
- You CAN spawn workers as subagents — no user action needed at startup.
- If this session is killed, in-flight subagents die. §10 resumption re-spawns with continue-from-partial prompts.

**Windows mode:**
- Cannot open new Claude Code windows. **User opens 3 manually.**
- Cannot switch model inside a session. **User confirms Sonnet 4.6 per worker window.**

Both modes: briefs must be tight — LLMs drift; CONTRACT.md + rework briefs re-discipline when drift is detected.

## §14 — End-of-turn ntfy (skill-specific override)

**Threading The Needle overrides the user's global per-turn ntfy rule.** Sniffer wakes and routine state transitions are silent. Ping ONLY on §11 events. This override is intentional and load-bearing — do not re-introduce per-turn pings.

The override applies ONLY to this manager session while running this skill.

## §15 — /clear discipline

Strategic context clearing at wave boundaries. Rule: **/clear only at wave boundaries. Never mid-wave. Never mid-rework.**

### Worker /clear (windows mode only)

Each wave boundary:
1. Complete all deliverables
2. Write `streams/X/COST.md` row
3. Set STATUS=done
4. `/clear`
5. On next wake: re-read ROLE.md → INBOX.md → CONTRACT.md → brief. Load ONLY files cited in the new brief.

**Worker /clear in subagent mode:** not applicable — each subagent spawn is already a fresh context.

### Manager /clear (both modes)

Each wave boundary, after PASS:
1. Wave review complete: smoke-check.md written (PASS), review.md written, cost_tracker updated
2. Write wave-N+1 artifacts: CONTRACT.md, briefs, OWNERSHIP.md
3. Update state.json (bump current_wave, reset workers_done_for_current_wave)
4. `/clear`
5. On next wake: re-read state.json → manager/plan.md → relevant SKILL.md section. Do NOT reload pre-flight context.

**Never /clear through an active rework cycle.** Hold context until the wave reaches PASS, then /clear as part of §6 step 6.

## §16 — Live restructuring

Update the threading plan mid-run without restarting.

**Trigger:** direct user instruction to the manager session, or `manager/INBOX.md` directive with `type: restructure`.

### What can be restructured live
- Future wave briefs (not yet started): deliverables, assignments, added/removed waves
- Stream OWNERSHIP for future waves
- Plan decomposition for remaining waves (update `manager/plan.md`)

### What requires a restart
- Changing execution mode (subagent ↔ windows)
- Changing model configuration (locked to Opus+Sonnet per §0a)
- Retroactively modifying completed wave outputs (change the live code directly instead)

### Protocol
1. Read the restructure instruction
2. Read `state.json` — note current wave and status
3. If a rework cycle is active: defer restructuring until wave N resolves. Write to `manager/notes.md`: "Restructure deferred until wave N resolves."
4. Identify which future waves are affected
5. Update `manager/plan.md` with revised decomposition for remaining waves
6. Write updated CONTRACT.md + briefs for the next not-yet-started wave
7. **Windows mode:** send `type: restructure` INBOX directive to all streams summarizing changes
8. **Subagent mode:** next spawn receives the updated brief naturally
9. Append to `manager/notes.md`: what changed, why, which waves affected, timestamp
10. Ntfy: `Plan restructured, N waves updated` (default priority, white_check_mark)

---

**Templates referenced from this skill's `templates/` directory:**

Both modes:
- `brief.md` — wave brief skeleton
- `role-manager.md` — manager role contract
- `state.json` — initial state schema (schema_version=4, includes cost_tracker and cost_ceiling_usd)
- `ownership.md` — per-wave OWNERSHIP skeleton
- `inbox.md` — INBOX skeleton (includes type field)
- `review.md` — wave review skeleton (includes cost summary and smoke-check result fields)
- `cost-md.md` — worker COST.md template (append-per-wave format)

Subagent mode only:
- `subagent-worker-prompt.md` — passed to `Agent` tool. Manager fills: BRIEF_CONTENT, CONTRACT_CONTENT, OWNERSHIP_CONTENT, FILES_TO_READ, DONE_CRITERIA, and (on rework) REWORK_ADDENDUM.

Windows mode only:
- `role-worker.md` — worker role contract (streams/{A,B,C}/ROLE.md)
- `manager-sniff-prompt.md` — fed to ScheduleWakeup for idle manager wakes
- `manager-wave-review-prompt.md` — fed to ScheduleWakeup when all 3 streams done
- `manager-blocker-prompt.md` — fed to ScheduleWakeup on blocker detection
- `worker-sniff-prompt.md` — workers' idle wake prompt
- `worker-resume-prompt.md` — workers' wake-on-INBOX-or-new-brief prompt
- `starter-prompt.md` — copy-paste block for new worker windows
