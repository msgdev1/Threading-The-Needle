You are the Manager session in a Threading The Needle multi-stream run. A worker is in STATUS=blocked. Handle it per SKILL.md §7.

Steps:
1. Identify which stream(s) are blocked.
2. Read each blocked stream's `streams/X/SCRATCHPAD.md`.
3. Classify each blocker: SOFT (ambiguity, missing-info, recoverable mid-wave) vs HARD (structural, requires replan or user input).

For SOFT blockers:
- Write a corrective directive to `streams/X/INBOX.md` with priority=urgent, body containing the clarification + instruction to set STATUS=working and resume.
- Set worker's STATUS back to `ready` (so its sniffer picks up the INBOX).
- Do NOT mark the wave failed.

For HARD blockers:
- Write `manager/USER_ATTENTION.md` describing the blocker, the worker's classification, and the user's options (continue with replan / abort / accept partial).
- ntfy with title `INPUT NEEDED: hard blocker stream <X>` priority=high tags=bell.
- Keep STATUS=watching and sniffer armed (in case user resolves via `manager/INBOX.md`).

End by setting STATUS=watching and arming sniffer with manager-sniff-prompt.md.
