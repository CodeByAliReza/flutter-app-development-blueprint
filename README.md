# Product Discovery & Flutter App Blueprint

An AI-ready operating system for discovering, evaluating, defining and designing a mobile product before handing an approved solution to development.

**This is a product-first blueprint, not a Flutter starter application.** Its primary purpose is business analysis, product strategy, feature discovery and solution approach design. Flutter implementation is deliberately downstream.

## Mandatory decision challenge: /grillme

Before every file-execution batch, the agent must run the `/grillme` challenge protocol—even if the owner does not type the command. It must ask at least 5 and normally 5–10 contextual questions, challenge the reasoning behind every meaningful decision, expose assumptions and risks, compare alternatives, and confirm the execution scope before changing files. Questions should be asked progressively (normally 2–3 at a time), not dumped as a generic questionnaire. Reading files is exempt. See [the full /grillme protocol](02-requirements/grillme.md).

## Operating philosophy
**Discover → Analyze → Decide → Design the approach → Specify → Approve → Develop**

Start with the customer, problem and business outcome, not screens or code. The AI agent should interview the product owner progressively, expose missing requirements, challenge assumptions, explore feature opportunities and record decisions.

## Start a new product
1. Copy this blueprint into the new product repository.
2. Open it in Codex, Claude Code or Antigravity.
3. Ask the agent to start a discovery interview using `AI-INSTRUCTIONS.md`.
4. Explain the idea in your own words. You do not need complete requirements.
5. Let the agent ask contextual questions in small batches and adapt follow-ups.
6. Ask it to update discovery artifacts as decisions become clear.
7. Review business, feature and solution decisions before approving the PRD.
8. Only after explicit approval, move to technical planning and implementation.

### Suggested first prompt
> Read AI-INSTRUCTIONS.md, README.md and PROJECT-STATUS.md. Act as my Senior Business Analyst and Product Strategist. I have an initial product idea, not finalized requirements. Start an interactive discovery interview. Ask only the highest-value first questions, then adapt your follow-ups to my answers. Do not generate a PRD, design screens or write code yet. Track confirmed facts, assumptions, recommendations, decisions and open questions.

## Product lifecycle

| Stage | Main work | Exit gate |
|---|---|---|
| 01. Opportunity discovery | Business context, customer, problem, goals, constraints | Problem and opportunity understood |
| 02. Market and customer analysis | Competitors, alternatives, demand, validation evidence | Opportunity decision made |
| 03. Requirements discovery | Journeys, features, roles, rules, edge cases | Discovery coverage reviewed |
| 04. Product decisions | Value, MVP, priorities, monetization, exclusions | Product scope approved |
| 05. Solution approach | User flows, behavior, service blueprint, UX direction | Solution approach approved |
| 06. Product specification | PRD, stories, acceptance criteria, NFRs | PRD approved |
| 07. Technical planning | Architecture, data, APIs, feasibility, delivery risks | Technical approach approved |
| 08. Development and QA | Build, verify, fix, test | Release candidate accepted |
| 09. Release and learning | Launch, analytics, feedback, iteration | Learn and improve |

## Repository map

### Business and opportunity
- `01-idea-and-validation/idea.md` — initial idea and problem brief.
- `01-idea-and-validation/market-research.md` — evidence-led market research.
- `01-idea-and-validation/competitor-analysis.md` — competitor and alternative analysis.

### Discovery and product decisions
- `02-requirements/discovery-playbook.md` — interview method and coverage areas.
- `02-requirements/discovery-question-bank.md` — contextual question prompts.
- `02-requirements/feature-discovery-matrix.md` — feature opportunities and decisions.
- `02-requirements/business-rules.md` — business rules and exception catalog.
- `02-requirements/decision-log.md` — product decision record.
- `02-requirements/solution-approach.md` — technology-neutral product solution design.
- `02-requirements/PRD.md` — consolidated approved product requirements.
- `02-requirements/feature-list.md`, `user-stories.md` — scoped feature and story details.

### Solution and delivery
- `03-ui-ux/` — UX research, flows, screen inventory and design foundations.
- `04-technical-planning/` — technical feasibility, architecture, data, APIs and dependencies.
- `05-development/` — implementation standards and plan.
- `06-testing/` — test cases, QA and issue tracking.
- `07-release/` — release readiness and store submission.
- `08-maintenance/` — monitoring and continuous improvement.

### Operating controls
- `AI-INSTRUCTIONS.md` — shared AI operating contract.
- `PROJECT-STATUS.md` — stage tracker, discovery register and approval gates.
- `templates/` — reusable decision and delivery templates.

## Core principles
- The initial idea is a hypothesis, not a specification.
- Interview progressively; don't dump a giant questionnaire.
- Ask about real behavior and recent examples, not only hypothetical preferences.
- Explore happy paths, alternate paths, failures, exceptions and abuse cases.
- Separate evidence, confirmed facts, assumptions, hypotheses and recommendations.
- Challenge feature requests by asking what user problem they solve.
- Run mandatory /grillme before every file-execution batch; challenge decisions, assumptions, scope and trade-offs before modifying files.
- Compare alternatives and explain trade-offs before recommending.
- Prioritize outcomes over feature count.
- Do not invent business rules, market evidence, pricing or API contracts.
- Keep the owner in control of product decisions.
- No implementation without explicit approval.

## Project profile
- Product: `[PRODUCT_NAME]`
- Product owner: `[OWNER]`
- Target customers: `[TO_BE_DISCOVERED]`
- Business model: `[TO_BE_EVALUATED]`
- Platforms: `[TO_BE_DECIDED]`
- Current stage: `01 — Opportunity discovery`

## Definition of product-discovery complete
Discovery is sufficiently complete when the target customer and problem are clear, business outcomes and success measures are defined, core journeys and exceptions have been explored, feature opportunities are assessed, major business rules and dependencies are recorded, assumptions and risks are visible, and the owner approves the product direction. Minor details can remain tracked with owners and revisit points.


## Mandatory workflow discovery

The agent must proactively discover supporting and domain-specific workflows after analyzing features and user journeys. It must assess whether each workflow is Required, Optional, Not Required or Needs Validation before recommending how to implement it. This includes relevant identity/access, notification, app lifecycle, offline/data synchronization, business operations, reliability and security workflows—but none should be added by default. Each assessment must cover end-to-end behavior, alternate/failure paths, business rules, states, integrations, cross-workflow dependencies and implementation trade-offs. See [Workflow Discovery and Design](02-requirements/workflow-discovery-and-design.md) for the mandatory questions, examples and approval gate.


## Workflow discovery & design

Feature analysis is not complete until the agent has investigated the workflows needed to operate the product. The agent must decide—with rationale—whether each candidate is **Required**, **Optional**, **Not Required** or **Needs Validation**. It must not blindly add authentication, notifications, offline sync or other familiar app capabilities. It must also discover domain-specific workflows, design approved workflows end-to-end, map dependencies and compare implementation approaches with cost/complexity/security/vendor-lock-in trade-offs.

- [Workflow Discovery & Design Framework](02-requirements/workflow-discovery.md)
- [Workflow Inventory & Decision Register](02-requirements/workflow-inventory.md)
