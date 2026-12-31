# Database and Data Model

## Scope
- Database technology: `[TECHNOLOGY]`
- Local / remote / both: `[CHOICE]`
- Schema version: `[VERSION]`
- Data owner / source of truth: `[SYSTEM]`

## Entity catalogue
| Entity | Purpose | Primary key | Sensitive fields | Relationships |
|---|---|---|---|---|
| `[ENTITY]` | `[PURPOSE]` | `[KEY]` | `[FIELDS / NONE]` | `[RELATIONS]` |

## Entity definition template
### `[ENTITY_NAME]`
| Field | Type | Required | Nullable | Constraints | Description |
|---|---|---|---|---|---|
| `id` | `[TYPE]` | Yes | No | Unique | Primary identifier |
| `[FIELD]` | `[TYPE]` | `[YES/NO]` | `[YES/NO]` | `[RULE]` | `[MEANING]` |

## Relationships and indexes
- Relationships:
- Foreign keys:
- Unique constraints:
- Indexes:
- Deletion behavior:

## Local persistence
If using Hive, SQLite, Isar or another local store, document box / table / collection names, adapter or migration strategy, serialization, encryption requirements, cache expiry and clear-data behavior.

## Synchronization
- Server/local ownership:
- Create/update/delete behavior:
- Conflict policy:
- Retry policy:
- Duplicate prevention:
- Last-sync metadata:

## Migrations
| Version | Change | Migration path | Tested |
|---|---|---|---|
| `[N]` | `[CHANGE]` | `[MIGRATION]` | `[YES/NO]` |

Never use production user data as test fixtures unless explicitly authorized and appropriately protected.
