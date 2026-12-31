# Product Requirements Document (PRD)

## Document control
- Product: `[PRODUCT_NAME]`
- Version: `0.1`
- Owner: `[OWNER]`
- Status: `Draft / In Review / Approved`
- Last updated: `[DATE]`

## 1. Overview
What is being built, for whom, and why?

## 2. Problem statement
`[PROBLEM AND EVIDENCE]`

## 3. Goals and non-goals
### Goals
- `[MEASURABLE GOAL]`
### Non-goals
- `[EXPLICITLY OUT OF SCOPE]`

## 4. Users and permissions
| Role | Description | Permissions | Restrictions |
|---|---|---|---|
| `[ROLE]` | `[DESCRIPTION]` | `[CAN]` | `[CANNOT]` |

## 5. User journeys
Describe the happy path and important alternative paths. Link to approved flow diagrams if available.

## 6. Functional requirements
| ID | Requirement | Priority | Acceptance criteria | Dependencies |
|---|---|---|---|---|
| FR-001 | `[REQUIREMENT]` | Must | `[OBSERVABLE RESULT]` | `[DEPENDENCY]` |

Use unique IDs. Acceptance criteria should be testable and avoid implementation-specific wording unless required.

## 7. Non-functional requirements
| Area | Requirement / target | How verified |
|---|---|---|
| Performance | `[TARGET]` | `[MEASUREMENT]` |
| Reliability | `[TARGET]` | `[TEST / MONITORING]` |
| Security | `[REQUIREMENT]` | `[REVIEW / TEST]` |
| Accessibility | `[REQUIREMENT]` | `[CHECK]` |
| Compatibility | `[OS / DEVICE RANGE]` | `[TEST MATRIX]` |
| Privacy | `[DATA HANDLING]` | `[REVIEW]` |

## 8. Data and integrations
- Data collected:
- Data stored locally:
- Backend systems:
- Third-party services:
- Data retention and deletion:
- Offline behavior:
- Sync and conflict behavior:

## 9. Analytics and success metrics
| Metric | Definition | Baseline | Target | Instrumentation |
|---|---|---|---|---|
| `[METRIC]` | `[DEFINITION]` | `[BASELINE]` | `[TARGET]` | `[EVENT]` |

Collect only data needed for a defined purpose.

## 10. Edge cases and failure states
Cover invalid input, empty data, slow network, no network, expired session, denied permissions, duplicate actions, partial failures and interrupted workflows.

## 11. MVP scope
### Included
- `[FEATURE]`
### Excluded
- `[FEATURE]`

## 12. Risks, assumptions and open questions
| Type | Description | Owner | Resolution date |
|---|---|---|---|
| Assumption / Risk / Question | `[DETAIL]` | `[OWNER]` | `[DATE]` |

## 13. Approval
- Product owner:
- Engineering:
- Design:
- Approval date:
