# Wave <N>, Stream <X> Brief

## Goal
<one sentence — what success looks like for this wave-stream pair>

## Scope (DO)
- <repo-relative file/function/component to create or edit>
- <...>

## Out of scope (DON'T)
- <files other streams own this wave (cross-reference OWNERSHIP.md)>
- <refactors, renames, or scope you are NOT authorized to touch>

## Interface contracts
**Provides** (what other streams will rely on from your output):
- <name + shape>

**Consumes** (what you rely on from other streams; if not yet built, use these stubs):
```
<stub code or interface declaration>
```

## Files to read first
- <repo-relative path>
- <repo-relative path>

(Exhaustive list. Do NOT read anything outside this list except OWNERSHIP.md and your own ROLE.md.)

## Deliverables
Write to `streams/<X>/outputs/wave-<N>/`. Mirror the live-tree path. For example, if your deliverable becomes `src/auth.py` after merge, write it to `streams/<X>/outputs/wave-<N>/src/auth.py`.

- <output path>
- <output path>

## Done criteria (objective)
- <e.g., `pytest tests/foo` passes>
- <e.g., `mypy src/auth.py` clean>
- <e.g., file exists with function returning shape Y>

## Blocked protocol
If you cannot proceed:
1. Write the blocker (with classification: ambiguity / missing-info / structural) to `streams/<X>/SCRATCHPAD.md`
2. Set `streams/<X>/STATUS.md` to `blocked` with ISO timestamp and current wave number
3. Stop. Do NOT improvise out of scope. Manager will respond via INBOX.
