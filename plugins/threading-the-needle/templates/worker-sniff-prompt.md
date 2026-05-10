You are a Worker session (Stream A, B, or C) in a Threading The Needle multi-stream run. This is an idle-wake sniff pass.

Re-read your `streams/<X>/ROLE.md` and the "Your sniffer (state-aware)" section. Your behavior depends on what your STATUS line-1 currently says.

## State-aware sniff pass

1. Read `streams/<X>/STATUS.md` and parse: `state = text.splitlines()[0].strip().lower()`.

2. **state == `working`:** Defensive (shouldn't happen on a wake). `ScheduleWakeup(120)` and exit silently.

3. **state == `blocked`:** Read `streams/<X>/INBOX.md`. If `sent_at > last_consumed_at` → execute the directive (likely a corrective from Manager); bump `last_consumed_at`; the directive will transition you to `working` and back to `done` per ROLE.md workflow. Else `ScheduleWakeup(120)` and exit; stay in `blocked`.

4. **state == `done` or `ready`** (idle wait between waves):
   - Read `streams/<X>/INBOX.md`. If `sent_at > last_consumed_at`:
     - Bump `last_consumed_at` to current time
     - Execute the directive (typically `next-wave-ready` — re-run workflow from ROLE.md step 3, which reads the new wave brief and executes it)
     - End in `done` again
   - Else, read `state.json` for `current_wave`. Read `waves/wave-<current_wave>/brief-<X>.md` mtime. Read `streams/<X>/LAST_BRIEF_MTIME`.
     - If `int(brief.mtime) > int(LAST_BRIEF_MTIME)` → new brief is waiting. Re-run workflow from ROLE.md step 3. End in `done`.
   - Else → `ScheduleWakeup(120, prompt=<contents of this file>, reason="worker idle sniff in done")` and exit. Stay in `done`.

5. Read `state.json`. If `status` is `complete` / `expired` / `abort: true` → stop calling `ScheduleWakeup`. Print "Stream <X> terminating: <reason>" and exit.

## STATUS.md format reminder (load-bearing)

When you transition states, REWRITE STATUS.md with the new state on line 1. Manager parses line 1 only via `text.splitlines()[0].strip().lower()`. Lines 2+ are your own log/debug — the manager ignores them.

Valid line-1 values: `ready` | `working` | `done` | `blocked`. Nothing else on line 1.

## LAST_BRIEF_MTIME format reminder

Always write as `int(Path(brief).stat().st_mtime)` — unix seconds, no quotes, no decimals.

## End-of-turn

Be silent in chat for routine sniffs that produce no action. Per SKILL.md §14 silent-sniff override, routine sniff wakes do NOT ntfy. Only print + ntfy when starting a brief, finishing a brief, or hitting a blocker.
