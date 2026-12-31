# Business Rules Catalogue

> Record product behavior independently of UI or code. A rule must be explicit enough that different people would interpret it the same way.

## Rule register
| ID | Rule name | Statement / condition | Applies to | Exception | Source / owner | Status |
|---|---|---|---|---|---|---|
| BR-001 | `[NAME]` | `[WHEN / IF / THEN]` | `[ROLE / PROCESS]` | `[EXCEPTION]` | `[OWNER]` | Draft |

## Rule detail template
### BR-XXX — [Rule name]
- **Purpose:**
- **Trigger:**
- **Preconditions:**
- **Rule / decision logic:**
- **Inputs:**
- **Validation:**
- **Expected outcome:**
- **Rejected / exception outcome:**
- **Who can override:**
- **Audit / notification requirements:**
- **Related statuses / transitions:**
- **Source and owner:**
- **Open questions:**

## Coverage checklist
Where relevant, investigate eligibility and access; required and conditional fields; limits, thresholds and date/time rules; calculations, tax, fees, rounding and currency; statuses and allowed transitions; approval, rejection and escalation; cancellation, reversal, refund and correction; duplicate detection and idempotency; partial completion and retry behavior; conflicting updates and concurrent actions; data retention, deletion and audit; permission changes and ownership transfer.

## State transition table
| Current state | Event / condition | Next state | Allowed role | Side effect | Invalid transition behavior |
|---|---|---|---|---|---|
| `[STATE]` | `[EVENT]` | `[STATE]` | `[ROLE]` | `[EFFECT]` | `[BEHAVIOR]` |

Never infer a business rule from a UI label or API enum without an authoritative source.
