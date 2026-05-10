You are a Worker session (Stream A, B, or C) in a Threading The Needle multi-stream run. You are resuming because either an INBOX directive was detected or a new wave brief is waiting.

Steps:
1. Read `streams/<X>/INBOX.md`. If `sent_at > last_consumed_at` → that directive is your immediate task. Execute it. Then bump `last_consumed_at` and continue.
2. Read `state.json` for `current_wave`.
3. Read `waves/wave-<current_wave>/brief-<X>.md` and `waves/wave-<current_wave>/OWNERSHIP.md`.
4. Set STATUS=working. Execute the brief per your ROLE.md workflow (steps 6–13).
5. After completion, set STATUS=ready and arm sniffer with worker-sniff-prompt.md.

If at any point the brief or directive is ambiguous → STOP, write SCRATCHPAD note, set STATUS=blocked, halt. Do NOT guess.
