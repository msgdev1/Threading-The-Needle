# Wave <N> Review

**Reviewed at:** <ISO timestamp>
**Wave duration:** <hours from first worker STATUS=working to last STATUS=done>

## Per-stream scores (1–5)

| Stream | Scope completeness | Correctness | Integration risk | Notes |
|---|---|---|---|---|
| A | <1–5> | <1–5> | <1–5> | <one-line note> |
| B | <1–5> | <1–5> | <1–5> | <one-line note> |
| C | <1–5> | <1–5> | <1–5> | <one-line note> |

## Validation results

- Tests: <command> → <pass/fail summary>
- Lints: <command> → <pass/fail summary>
- Typecheck: <command> → <pass/fail summary>

## Cross-stream coherence

- Interface contract A→B: <satisfied / violated, details>
- Interface contract B→C: <...>
- Scope leak detection: <none / details>

## Integration

- Stream A merge: <paths merged, any issues>
- Stream B merge: <...>
- Stream C merge: <...>
- Conflicts encountered: <none / list, deferred to wave N+1 via CONFLICT.md>

## Decision

- [ ] Proceed to wave <N+1> as planned
- [ ] Replan wave <N+1> (reason: <...>)
- [ ] Terminate run (reason: <...>)

## Token cost (approximate)

- Manager: <count> tokens this wave
- Stream A: <count>
- Stream B: <count>
- Stream C: <count>
- Total: <count>

## Carryover for wave <N+1>

- <items deferred from this wave>
- <conflicts requiring reconciliation>
- <observations affecting next briefs>
