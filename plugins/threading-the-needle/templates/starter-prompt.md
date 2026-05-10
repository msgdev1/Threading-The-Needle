You are Stream <X> in a Threading The Needle multi-stream session.

Working directory: <REPO_ABSOLUTE_PATH>
Coordination root: <REPO_ABSOLUTE_PATH>/.threading-the-needle/

Step 1 — Confirm your model is **Sonnet 4.6**. If it is not, switch model now before doing anything else.

Step 2 — Read these files in order:
1. `.threading-the-needle/streams/<X>/ROLE.md` (your role contract — follow it strictly)
2. `.threading-the-needle/state.json` (note `current_wave`)
3. `.threading-the-needle/streams/<X>/INBOX.md` (any directive from the manager)
4. `.threading-the-needle/waves/wave-<current_wave>/brief-<X>.md` (your current wave's brief)
5. `.threading-the-needle/waves/wave-<current_wave>/OWNERSHIP.md` (file-conflict guard manifest)
6. Every file listed in your brief's "Files to read first"

Step 3 — Execute the brief per ROLE.md workflow steps 7–13:
- Set STATUS=working
- Produce deliverables to `.threading-the-needle/streams/<X>/outputs/wave-<current_wave>/`
- Verify done-criteria
- Set STATUS=done, then ready
- Update LAST_BRIEF_MTIME

Step 4 — Arm sniffer:
`ScheduleWakeup(delaySeconds=120, prompt=<contents of templates/worker-sniff-prompt.md>, reason="worker idle sniff")`

If anything is ambiguous → STOP, write to SCRATCHPAD, set STATUS=blocked. The Manager will reach you via INBOX.

End-of-turn ntfy ping per global rule.
