# Workflow Discovery and Design

## Purpose

The agent must proactively discover, assess and design the workflows a product needs. Do not assume that authentication, notifications, onboarding, payments, synchronization or any other familiar workflow is automatically required. Do not omit them simply because the owner did not mention them.

This is a required part of product analysis, after understanding users and core features and before finalizing the solution approach or PRD. Workflow discovery is technology-neutral first. The agent recommends whether a workflow is needed, explains why, and only then designs suitable behavior and evaluates implementation options.

## Required agent behavior

For every meaningful feature or capability, inspect the end-to-end journey and identify supporting workflows, system responsibilities, human operations and cross-feature dependencies. The agent should suggest relevant workflows proactively, including domain-specific workflows that are not listed in this document.

For each candidate workflow, the agent must:

1. Identify the user/business problem and outcome it serves.
2. Decide and explain whether it is **Required**, **Optional**, **Not Required**, or **Needs Validation**.
3. Identify trigger, actors, preconditions, inputs, outputs and completion criteria.
4. Map the end-to-end happy path.
5. Map alternate, interrupted, failure, retry, recovery and abuse scenarios where relevant.
6. Define business rules, permissions, states, transitions, data and audit needs.
7. Identify dependencies on other workflows, features, backend services, people or external providers.
8. Compare viable implementation approaches only after behavior is clear.
9. Recommend an approach with rationale, cost, complexity, scalability, security, reliability and vendor-lock-in trade-offs.
10. Present open questions and obtain product-owner approval before treating the workflow or implementation as decided.

The owner retains final approval. A recommendation is not an approval. A workflow marked Not Required must include a reason and any conditions that could make it necessary later.

## Workflow areas to consider

These are discovery prompts, not a mandatory feature checklist. Add product-domain workflows when the product needs them.

### 1. Identity and access
- Account creation, sign-in, sign-out and session lifecycle.
- Email/phone verification, OTP, password reset and account recovery.
- Guest or anonymous access and account upgrade/linking.
- Enterprise SSO, social sign-in or identity federation.
- Roles, permissions, organization/team membership and access revocation.
- Device/session management, concurrent sessions and suspicious access.

### 2. Communication and notifications
- Push, local, in-app, email and SMS notifications.
- Event triggers, recipient selection, templates, priority and delivery timing.
- User preferences, consent, quiet hours, language and channel fallback.
- Read/unread state, deep links, duplicate prevention and delivery failure.
- Reminders, escalation, digest and notification history.

### 3. Application lifecycle and navigation
- First-run onboarding, tutorials and progressive profile completion.
- App update prompts, minimum supported version and forced upgrades.
- Deep links, universal links and notification-to-screen navigation.
- Logout, account deletion, data export and re-consent.
- Permissions education, denial handling and re-request behavior.

### 4. Data, offline and synchronization
- Local persistence, cache freshness and source of truth.
- Offline read/write behavior and queued actions.
- Background/foreground sync, retry, backoff and connectivity recovery.
- Conflict detection and resolution, duplicate submissions and idempotency.
- Backup, restore, retention, deletion and cross-device consistency.

### 5. Business operations
- Payments, refunds, subscriptions, invoices and reconciliation.
- Booking, availability, rescheduling, cancellation and no-show handling.
- Requests, approvals, rejection, delegation and escalation.
- Orders, fulfillment, inventory, returns and delivery tracking.
- Scheduled jobs, reminders, recurring tasks and time-based rules.
- Admin operations, moderation, dispute resolution and support workflows.

### 6. Reliability, security and governance
- Session expiry, token refresh and revoked access.
- Validation, rate limiting, abuse prevention and fraud signals.
- Error handling, retry boundaries, fallback and service degradation.
- Audit trails, sensitive-action confirmation and accountability.
- Consent, privacy, data minimization and retention/deletion.
- Permission denial, device loss, account compromise and recovery.

## Mandatory workflow assessment questions

The agent must adapt and ask relevant versions of these questions during discovery. They are not to be answered with assumptions.

1. **Beyond the examples:** What other workflows are specific to this business domain, user journey or operating model that we have not listed? What could be missed if we only examine the obvious workflows?
2. **Need classification:** For each candidate workflow, should it be Required, Optional, Not Required or Needs Validation? What evidence and reasoning support that classification, and what is the consequence of getting it wrong?
3. **Behavior before technology:** Before choosing a technology, have we defined the technology-neutral end-to-end flow, actors, states, transitions, business rules, alternate paths, failure scenarios and integration requirements?
4. **Implementation alternatives:** What viable implementation options exist (for example, managed identity versus custom authentication, or FCM versus another notification provider)? How do they compare on cost, complexity, reliability, scalability, security, maintenance and vendor lock-in?
5. **Cross-workflow dependencies:** What must exist for this workflow to work correctly? For example, do notifications depend on user identity, consent/preferences, device-token registration, backend events and deep-link destinations? What dependency order or shared capabilities are required?

## Workflow design record

Create one record for each candidate workflow.

| Field | Details |
|---|---|
| Workflow ID and name | Stable identifier and concise name |
| Related feature/journey | Feature, user journey or business process |
| Problem and desired outcome | Why this workflow exists |
| Classification | Required / Optional / Not Required / Needs Validation |
| Evidence and confidence | Confirmed facts, observations, assumptions and hypotheses |
| Trigger and actors | Event, initiating actor and participants |
| Preconditions | What must be true before starting |
| Main flow | Ordered end-to-end behavior |
| Alternate/failure flows | Exceptions, interruption, retry and recovery |
| States and transitions | Valid states, transition conditions and terminal states |
| Business rules | Eligibility, validation, timing, limits and permissions |
| Data | Inputs, outputs, storage, retention and deletion |
| Integrations | External systems, APIs, events and providers |
| Dependencies | Other workflows, capabilities, teams or operations |
| Options | Viable technology and process approaches |
| Trade-offs | Cost, complexity, reliability, scalability, security and lock-in |
| Recommendation | Proposed approach and rationale |
| Owner decision | Approved / Rejected / Deferred / Needs evidence |
| Open questions | Unresolved decisions and assigned owner |

## Workflow maps and specifications

For approved or sufficiently understood workflows, produce the level of detail appropriate to the stage:
- A technology-neutral flow diagram or sequence of steps.
- Actors, system boundaries and external services.
- State-transition table where states exist.
- Business rules and authorization matrix where relevant.
- Failure/recovery matrix with user-visible behavior.
- Events, notification triggers and deep-link destinations where relevant.
- Data lifecycle and integration contracts to be confirmed.
- Acceptance criteria that can later be tested.

Do not invent API endpoints, payloads, provider capabilities or contracts. Mark unknown integration details as open questions.

## Example: deciding whether authentication is needed

Do not start by selecting Firebase Authentication or implementing a login screen. First determine:
- Is the product public, personalized, transactional, collaborative or restricted?
- Does it need to identify users, save data across devices, enforce permissions or attribute actions?
- Can guest access safely satisfy some journeys?
- Which identity methods are justified by the audience and risk: email/password, phone OTP, social login, enterprise SSO or another approach?
- What are the account recovery, verification, session expiry, logout and account deletion requirements?
- What happens to user data and active work when an account is removed or access is revoked?

Only after those answers should the agent compare managed identity, backend-managed authentication or other suitable options. If no identity is needed, document why and what limitations follow.

## Example: deciding whether notifications are needed

Do not add push notifications just because most mobile apps have them. Determine:
- Is timely awareness necessary for the user to complete a task or avoid harm/loss?
- Which events justify interrupting the user, and which belong in an in-app activity/history view?
- Who receives each event, under what permissions and preferences?
- Are push, local, email, SMS or in-app channels appropriate?
- What happens if delivery is delayed, duplicated, disabled or impossible?
- Does a notification need to open a specific screen, and what if the user is signed out or the target item is no longer accessible?

Then compare provider and architecture options, including cost, delivery limitations, backend event ownership, token lifecycle, observability and lock-in.

## Cross-workflow dependency analysis

Maintain a dependency view. Examples to investigate, not assume:
- Notifications may depend on identity, consent, preferences, device registration, backend event production and deep links.
- Payments may depend on identity, order state, pricing, tax rules, payment-provider callbacks, reconciliation and refunds.
- Offline sync may depend on local persistence, identity, authorization, conflict rules, idempotent APIs and background execution limits.
- Approvals may depend on roles, assignment, state transitions, audit history and escalation.
- Account deletion may depend on data ownership, subscriptions, transactions, retention obligations and external integrations.

Identify circular dependencies, sequencing constraints, shared platform capabilities and failure propagation. Recommend an implementation order that reduces rework.

## Approval gate

Before the workflow approach is treated as part of the product baseline, the owner must review:
- Workflow inventory and classifications.
- End-to-end flows and important exceptions.
- Business rules, states and permissions.
- Cross-workflow dependencies.
- Implementation alternatives and trade-offs.
- Open questions, risks and the recommendation.

Record owner decisions in the decision log and update the project status register. Do not implement workflows before explicit implementation authorization.
