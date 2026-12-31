# Workflow Inventory & Decision Register

> Populate this inventory from product discovery. The categories below are prompts, not a default feature list. Mark a workflow Not Required when there is no justified need and record why.

## Decision statuses
- **Required:** Needed for core product value, an approved journey, explicit business rule or material control.
- **Optional:** Valuable but not essential for first useful release.
- **Not Required:** No justified need in this product context; document rationale.
- **Needs Validation:** Insufficient evidence or unresolved business decision.

## Workflow inventory
| ID | Workflow | Category | Triggering feature / journey | Status | Rationale / consequence if omitted | Dependencies | Release stage | Evidence / confidence | Owner decision |
|---|---|---|---|---|---|---|---|---|---|
| WF-001 | `[WORKFLOW]` | `[CATEGORY]` | `[FEATURE/JOURNEY]` | Needs Validation | `[WHY / CONSEQUENCE]` | `[DEPENDENCIES]` | `[MVP/LATER/EXCLUDE]` | `[EVIDENCE]` | Pending |

## Candidate categories to assess
- Identity, authentication, authorization and account lifecycle
- Onboarding, profile and preferences
- Notifications, reminders and communication
- Deep links and external entry points
- Offline use, persistence, synchronization and conflict resolution
- Payments, subscriptions, billing and refunds
- Booking, scheduling, cancellation and reminders
- Orders, delivery, returns and disputes
- Approval, review, escalation and delegation
- Upload/download, media and document handling
- Search, matching and recommendations
- Admin, moderation, support and reporting
- Analytics, experimentation and attribution
- Privacy, consent, security, abuse prevention and audit
- Reliability, error handling, monitoring and recovery
- Domain-specific workflows discovered from this product

## Workflow dependency map
| Workflow ID | Depends on | Provides capability to | Shared owner / source of truth | Ordering or circularity concern |
|---|---|---|---|---|
| `[WF-ID]` | `[WF-IDs]` | `[WF-IDs]` | `[OWNER]` | `[DETAIL]` |

## Workflow decision record
### WF-XXX — [Workflow name]
- **Status:** Required / Optional / Not Required / Needs Validation
- **Confidence:** High / Medium / Low
- **Problem and outcome:**
- **Evidence / originating feature or journey:**
- **Consequence if omitted:**
- **Alternatives considered:**
- **Recommendation and rationale:**
- **Dependencies:**
- **Proposed release stage:**
- **Owner decision:** Pending / Approved / Rejected / Deferred
- **Open questions:**

## Review checklist
- [ ] Workflow list is derived from the product's features, users and business processes.
- [ ] No common workflow has been included just because other apps use it.
- [ ] Domain-specific workflows have been considered.
- [ ] Every candidate has a status and rationale.
- [ ] Every Required or MVP-selected workflow has a detailed design.
- [ ] Failure, alternate and recovery paths are documented.
- [ ] Dependencies and shared capabilities are mapped.
- [ ] Implementation alternatives are compared where relevant.
- [ ] Product owner decisions are recorded separately from agent recommendations.
