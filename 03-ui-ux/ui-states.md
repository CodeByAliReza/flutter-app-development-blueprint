# Mobile UI States

Design states as part of the feature, not as cleanup after the happy path.

| State | Expected behavior |
|---|---|
| Initial/loading | Explain what is loading; avoid blank screens |
| Populated | Show current data, hierarchy and available actions |
| Empty | Explain why there is no content and offer a relevant next step |
| No results | Reflect query/filter and allow adjustment |
| Error | Explain what failed and how to recover |
| Offline | Distinguish cached data from unavailable remote actions; show sync state |
| Partial | Identify what succeeded and what remains |
| Disabled | Explain why an action is unavailable when not obvious |
| Permission denied | Explain impact and offer settings or alternative path |
| Success | Confirm the actual outcome, not merely request submission |
| Pending | Show processing; never label it completed |
| Session expired | Preserve safe input and provide re-authentication |

## Offline-first behavior
Document cached data freshness, actions allowed offline, queued writes, retries, timeout/auth expiry, conflict resolution and how pending/failed/server-confirmed changes differ. Do not show a write as synced until the server confirms it.

## Interruption and lifecycle
For resumable work consider backgrounding, process death, rotation, network loss, permission changes, deep-link return and notification entry. Restore safe progress and explain what must be repeated.
