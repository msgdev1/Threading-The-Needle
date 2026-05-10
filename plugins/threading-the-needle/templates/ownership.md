# Wave <N> File Ownership

This manifest declares which stream may write which file during wave <N>. Workers MUST consult this before any Edit/Write outside their own `streams/X/` subtree.

## Rules
- **exclusive write** — only the named stream may produce this file in `outputs/wave-<N>/`
- **read-only** — no stream may modify this file in this wave; reads are allowed if cited by a brief
- **manager-only** — the Manager will produce/edit this file during wave review (e.g., during integration); no worker writes

## Manifest

| Repo-relative path | Owner | Mode |
|---|---|---|
| <e.g., src/auth.py> | Stream A | exclusive write |
| <e.g., tests/auth_test.py> | Stream B | exclusive write |
| <e.g., docs/auth.md> | Stream C | exclusive write |
| <e.g., src/db.py> | (none) | read-only |
| <e.g., CHANGELOG.md> | Manager | manager-only |

## Conflict policy
If a worker's brief calls for writing a path not listed here, or listed under a different stream → STATUS=blocked, write SCRATCHPAD note, halt. Manager will resolve via INBOX.

If two streams' deliverables converge on the same path during wave review (despite this manifest) → Manager halts merge, writes `waves/wave-<N>/CONFLICT.md`, defers reconciliation to wave <N+1>.
