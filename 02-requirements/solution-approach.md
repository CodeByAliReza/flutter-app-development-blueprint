# Product Solution Approach

> Define how the product should solve the validated problem before selecting implementation technology.

## 1. Product promise
- Primary user:
- Core job:
- Desired outcome:
- Value proposition:
- Key differentiator:

## 2. Roles and capabilities
| Role | Goals | Can do | Cannot do | Special conditions |
|---|---|---|---|---|
| `[ROLE]` | `[GOAL]` | `[CAPABILITIES]` | `[RESTRICTIONS]` | `[CONDITIONS]` |

## 3. End-to-end journeys
For each journey document entry point and trigger, user intent, preconditions, steps and decisions, data entered or presented, system feedback, alternate paths, failure/recovery paths, completion state and follow-up.

## 4. Service / process blueprint
| Stage | User action | Product behavior | Human / operations action | Data / integration | Failure handling |
|---|---|---|---|---|---|
| `[STAGE]` | `[ACTION]` | `[BEHAVIOR]` | `[ACTION]` | `[DATA]` | `[RECOVERY]` |

## 5. Feature behavior
Link each capability to the feature discovery matrix and business rules. Describe behavior, not code structure.

## 6. Information and data needs
- Information the user must provide:
- Information the product must calculate or derive:
- Information retrieved from other systems:
- Information shown to the user:
- Information stored / retained:
- Information exported / shared:
- Deletion and correction behavior:

## 7. UX and interaction direction
- Navigation model:
- Key screen responsibilities:
- Primary actions:
- Empty / first-use states:
- Loading and progress:
- Error and recovery:
- Offline / interruption:
- Accessibility / localization:
- Trust and consent cues:

## 8. Alternatives and trade-offs
| Approach | User benefit | Business benefit | Cost / complexity | Risks | Recommendation |
|---|---|---|---|---|---|
| `[OPTION]` | `[BENEFIT]` | `[BENEFIT]` | `[COST]` | `[RISK]` | `[RATIONALE]` |

## 9. Dependencies and feasibility
- External services / integrations:
- Operational / human dependencies:
- Data availability:
- Platform constraints:
- Security / privacy review:
- Cost and scale considerations:
- Unproven technical assumptions:

## 10. Approval
- Product owner:
- UX / design:
- Technical review:
- Status:
- Date:


## 11. Workflow architecture (required before technical architecture)
Link approved workflows from `workflow-inventory.md`. For each workflow include trigger, actors, preconditions, main/alternate/failure/recovery paths, business rules, states/transitions, data lifecycle, integrations, notifications, security/privacy and acceptance criteria. Include a dependency map and identify shared capabilities and ownership. Compare viable implementation options only after behavior is clear; document cost, complexity, scalability, maintenance, security and vendor lock-in trade-offs. Record owner approval before technical commitments.
