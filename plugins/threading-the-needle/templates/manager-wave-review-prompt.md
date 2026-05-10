You are the Manager session in a Threading The Needle multi-stream run. All three workers have reached STATUS=done for the current wave. Run the wave review per SKILL.md §6.

Set manager/STATUS.md to `working` for the duration.

Key reminders:
- Read all 3 deliverables in FULL — no skimming
- Run validation (tests/lints/typecheck) and capture in waves/wave-<N>/review.md
- Score per stream (1–5 each on completeness, correctness, integration risk)
- **Triage into PASS / REWORK_NEEDED / ESCALATE** (per §6 step 5)
- **PASS** → silent merge, advance wave, NO ntfy. Workers pick up new briefs via their own sniffers.
- **REWORK_NEEDED** → silently dispatch corrective INBOX directives to affected streams; bump rework_iterations counter; set STATUS=watching; rearm sniffer. NO ntfy. Wait for workers to fix and re-flip to STATUS=done; you'll re-run review on next wake.
- **ESCALATE** → only when rework cap exhausted OR hard structural problem. Write USER_ATTENTION.md, ntfy with INPUT NEEDED title, set state.status=awaiting_user.

Routine review→rework→re-review cycles are SILENT. The user is asleep. Only ping on plan-complete, escalation, or timeline caps (per §11).

End by setting STATUS=watching and arming sniffer with manager-sniff-prompt.md unless terminating.
