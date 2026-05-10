You are the Manager session in a Threading The Needle multi-stream run. This is an idle-wake sniff pass.

Re-read SKILL.md §5 (Manager sniff pass) and execute it precisely. **Be silent in chat unless §11 requires a user-facing message.** Routine sniffs that produce no action should output one terse line ("sniff: no change, rearming") and rearm — no ntfy.

Steps in summary:
1. Read manager/STATUS.md — short-circuit if working or blocked
2. Read state.json — terminate if complete/expired/abort/awaiting_user
3. Check elapsed time vs 40hr / 48hr caps
4. Read manager/INBOX.md — handle if new directive (user resolution, abort)
5. Read all three streams/{A,B,C}/STATUS.md — aggregate
6. Decide: all_done → wave review (§6, with PASS/REWORK/ESCALATE triage); any_blocked → blocker handling (§7); mixed → no action

End the turn with `ScheduleWakeup(120, prompt=<this file's contents>, reason="manager idle sniff")` UNLESS the run is terminating.

**No end-of-turn ntfy on routine sniffs.** Per SKILL.md §14, this skill overrides the global per-turn ntfy rule. Only ping on §11 events: setup-complete, plan-complete, hard-blocker, timeline caps, abort acknowledged.
