# Workflow Discovery & Design Framework

> Mandatory product-analysis stage. The agent must discover which application workflows are required, optional, unnecessary or need validation. Never assume a workflow is required just because it is common in mobile apps.

## 1. Objective

After understanding the product's users, features, business rules and journeys, proactively identify the end-to-end workflows needed to make the product operate as a coherent service.

A feature is a user-facing capability. A workflow coordinates actors, events, rules, data, systems and outcomes across one or more features. Do not stop at a feature list: determine how the product works from trigger to completion, including operations behind the UI.

## 2. Workflow discovery responsibilities

For every project, inspect the discovered features, personas, journeys, business rules, data needs and operating model. Generate a candidate workflow inventory. Include domain-specific workflows, not only common infrastructure.

Consider (but do not blindly include) these categories:

### Identity, access and trust
- Registration, sign-in, sign-out and guest access
- Email/phone verification, OTP, password reset and account recovery
- Social sign-in, enterprise SSO, MFA and device/session management
- Roles, permissions, invitations, account suspension and deletion
- Consent, identity verification and audit history

### Communication and engagement
- Push, local, in-app, email and SMS notifications
- Device token registration and refresh
- Notification preferences, quiet hours, templates and localization
- Event triggers, scheduling, retries, delivery status and escalation
- Deep links and notification-to-screen navigation

### App lifecycle and user experience
- Onboarding, tutorials and first-run setup
- Profile setup, preferences and personalization
- App update, maintenance mode and forced upgrade
- Deep links, universal links and navigation from external sources
- Feedback, help, support and account closure

### Data, connectivity and reliability
- Online/offline behavior and local persistence
- Background sync, retries, conflict resolution and queue processing
- Upload/download, file processing and media handling
- Backup, restore, export, retention and deletion
- Error reporting, observability, recovery and service degradation

### Business-domain operations
- Payments, billing, subscriptions, refunds and receipts
- Booking, scheduling, cancellation, rescheduling and no-shows
- Orders, fulfillment, delivery, returns and disputes
- Approval, rejection, review, escalation and delegation
- Search, matching, recommendations and ranking
- Content publishing, moderation, reporting and abuse handling
- Inventory, resource allocation, check-in and tracking
- Admin, customer support, reconciliation and operational reporting

### Platform and governance
- Permissions for camera, location, files, contacts or notifications
- Privacy, consent, data access and account deletion
- Fraud prevention, abuse controls and rate limiting
- Analytics, attribution, experimentation and feature rollout
- Accessibility, localization and regional behavior

## 3. Required workflow decision

For every candidate workflow, the agent must recommend exactly one status:

- **Required** — necessary for the product promise, a core journey, an explicit business rule or a material risk/control.
- **Optional** — useful enhancement but not necessary for the first useful release.
- **Not Required** — no justified need in this product context; document the reason.
- **Needs Validation** — evidence or a business decision is missing; do not silently include it.

The agent must provide:
- Workflow name and category
- Status and confidence
- User/business problem addressed
- Evidence or feature/journey/rule that triggered discovery
- Consequence if omitted
- Recommended MVP / later / exclude placement
- Owner decision and approval state

The agent may recommend, but the product owner has final authority. Do not silently add workflows to scope.

## 4. Workflow design specification

For every Required workflow, and any Optional workflow selected for MVP, document:

1. **Purpose and outcome** — why it exists and how success is recognized.
2. **Actors and systems** — users, roles, administrators, backend services and third parties.
3. **Trigger** — user action, system event, schedule, external callback or operational action.
4. **Preconditions** — account state, permissions, data, eligibility and dependencies.
5. **Main flow** — numbered end-to-end steps from trigger to outcome.
6. **Alternate flows** — valid variations and branches.
7. **Failure and recovery flows** — timeouts, invalid data, service outage, interruption, denial, retry, duplicate and partial completion.
8. **Business rules** — validations, eligibility, limits, calculations, permissions and decisions.
9. **States and transitions** — state names, events, allowed transitions and terminal states.
10. **Data lifecycle** — data created, read, updated, stored, shared, retained, deleted and source of truth.
11. **Notifications and communication** — event, recipient, channel, timing, preference and failure behavior.
12. **Integrations** — APIs, external providers, webhooks, callbacks and operational dependencies.
13. **Security and privacy** — authentication/authorization boundary, secrets, sensitive data, consent and abuse cases.
14. **Operational needs** — monitoring, support, audit, reconciliation and manual fallback.
15. **Acceptance criteria** — observable outcomes that can be tested.
16. **Open questions and assumptions** — unresolved items with impact and owner.

Use a Mermaid flowchart or sequence diagram when it clarifies behavior. Diagrams must agree with the written rules and must not conceal unresolved decisions.

## 5. Compare implementation approaches

After the business workflow is understood, compare viable implementation options. Do not select a provider or technology before requirements are clear.

For each option compare:
- Functional fit and user experience
- Security, privacy and control
- Initial implementation complexity and ongoing maintenance
- Direct cost and usage-based cost
- Scalability and reliability
- Vendor lock-in, portability and exit cost
- Team capability and delivery risk
- Integration and operational requirements

For example, authentication alternatives may include managed identity providers, custom backend authentication, enterprise identity or guest-first access. Notification options may include platform push providers, a managed messaging service, an existing backend provider or local-only notifications. These are examples, not default recommendations.

State assumptions and identify what evidence is needed to choose. Recommend one approach with reasons and trade-offs, but obtain owner approval before locking the decision.

## 6. Cross-workflow dependency analysis

Build a dependency map. Examples to investigate, not assume:
- Push notifications may depend on user/device identity, token lifecycle, backend event generation, preferences and deep-link routing.
- Password recovery may depend on verified contact channels, rate limits, expiry rules and abuse protection.
- Payments may depend on identity, order/booking state, payment provider callbacks, reconciliation and refund rules.
- Offline workflows may depend on local persistence, conflict policy, retry queues and clear user feedback.
- Account deletion may depend on billing, legal retention, owned content, audit and third-party data deletion.

Identify circular dependencies, shared services, ordering constraints, single points of failure and duplicated responsibilities. Document which workflow owns each shared capability.

## 7. Workflow inventory and decision matrix

Maintain `workflow-inventory.md` with one row per candidate:
- ID
- Workflow/category
- Triggering feature or journey
- Status (Required / Optional / Not Required / Needs Validation)
- Rationale and consequence if omitted
- Dependencies
- Proposed release stage
- Confidence/evidence
- Owner decision

Do not mark a workflow approved merely because the agent recommended it.

## 8. Completion gate

Workflow analysis is ready for owner review when:
- Candidate workflows have been generated from product context, not just a generic checklist.
- Each candidate has a justified status and rationale.
- Required and MVP-selected workflows have end-to-end designs.
- Alternate, failure and recovery paths are considered.
- Business rules, state transitions, data, integrations and operational needs are explicit.
- Cross-workflow dependencies are mapped.
- Implementation options and trade-offs are compared where a technical choice is needed.
- Assumptions and validation needs are visible.
- The owner has approved the workflow scope and approach.

Only then should technical planning translate approved workflow designs into architecture and implementation tasks.


## 9. Mandatory workflow assessment questions

Adapt these questions to the product; do not answer them with assumptions.

1. **Beyond the examples:** What other workflows are specific to this business domain, user journey or operating model? What could be missed if we examine only obvious workflows?
2. **Need classification:** Is each candidate Required, Optional, Not Required or Needs Validation? What evidence supports that classification, and what is the consequence of getting it wrong?
3. **Behavior before technology:** Have we defined the technology-neutral end-to-end flow, actors, states, transitions, business rules, alternate paths, failure scenarios and integration requirements before choosing technology?
4. **Implementation alternatives:** What viable options exist (e.g. managed identity vs custom authentication, FCM vs another notification provider)? Compare cost, complexity, reliability, scalability, security, maintenance and vendor lock-in.
5. **Cross-workflow dependencies:** What must exist for this workflow to work correctly? Consider identity, consent/preferences, device-token registration, backend events, deep links, dependency order and shared capabilities.

## 10. Example: deciding whether authentication is needed

Do not start by selecting Firebase Authentication or implementing a login screen. Determine whether the product is public, personalized, transactional, collaborative or restricted; whether it needs identity, cross-device data, permissions or attribution; whether guest access is sufficient; which identity methods fit the audience and risk; and what account recovery, verification, session expiry, logout, deletion and revocation require. Only then compare managed identity, backend-managed authentication or other options. If identity is unnecessary, document why and the resulting limitations.

## 11. Example: deciding whether notifications are needed

Do not add push notifications just because most apps have them. Determine whether timely awareness is necessary, which events justify interruption, who receives each event, what permissions/preferences apply, which channels fit, what happens on delayed/duplicate/disabled delivery, and whether deep links remain valid for signed-out or unauthorized users. Then compare provider and architecture options, costs, delivery limits, backend event ownership, token lifecycle, observability and lock-in.
