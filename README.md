# Flutter App Development Blueprint

A reusable, AI-ready operating system for taking a mobile app from an initial idea to a production release and ongoing maintenance.

This repository is a **process and documentation template**, not a prebuilt Flutter application. Copy it into a new project, complete each phase, and use its approval gates to prevent premature implementation.

## How to use

1. Create a new repository from this template or copy this folder.
2. Replace all `[PLACEHOLDER]` values with project-specific information.
3. Start at `01-idea-and-validation/idea.md`.
4. Complete each phase and obtain the approval described in `PROJECT-STATUS.md`.
5. Use `AI-INSTRUCTIONS.md` as the shared operating contract for Claude Code, Codex, Antigravity, or another coding agent.
6. Keep decisions and changes documented. Never treat generated output as automatically approved.

## Development lifecycle

| Phase | Outcome | Exit condition |
|---|---|---|
| 01. Idea & validation | Evidence-backed problem and target user | Problem and opportunity approved |
| 02. Requirements | Agreed scope, user stories and acceptance criteria | MVP scope approved |
| 03. UI/UX | User flows, screen inventory and design system | UX and visual direction approved |
| 04. Technical planning | Architecture, data, API and dependency decisions | Technical design approved |
| 05. Development | Working features delivered in small increments | Feature acceptance criteria pass |
| 06. Testing | Verified quality and known-issue list | Release criteria pass |
| 07. Release | Signed, store-ready build and release notes | Release approved and published |
| 08. Maintenance | Monitoring, support and improvement process | Ongoing ownership assigned |

## Repository map

- `01-idea-and-validation/` — problem, market, competitor and validation work.
- `02-requirements/` — PRD, user stories and prioritized features.
- `03-ui-ux/` — design direction, screen inventory and design system.
- `04-technical-planning/` — architecture, data, API, dependencies and ADRs.
- `05-development/` — coding standards, folder structure and implementation plan.
- `06-testing/` — test cases, bug reports and QA checklist.
- `07-release/` — build, store submission and release notes.
- `08-maintenance/` — operations, monitoring and maintenance.
- `AI-INSTRUCTIONS.md` — instructions for AI coding agents.
- `PROJECT-STATUS.md` — phase gates and current project status.
- `templates/` — reusable templates for tasks, decisions and reviews.

## Working principles

- Validate the problem before building the solution.
- Define the MVP before designing every possible feature.
- Prefer simple, maintainable architecture over fashionable complexity.
- Make UI states explicit: loading, empty, success, error, offline and permission denied.
- Keep secrets out of source control.
- Do not invent API contracts, business rules or product requirements.
- Write tests for important business logic and risky flows.
- Review AI-generated code before accepting it.
- Record important technical decisions and their trade-offs.
- Ship a small, reliable product before expanding scope.

## Project setup

Fill in the project profile:

- Product name: `[PRODUCT_NAME]`
- One-line description: `[DESCRIPTION]`
- Platforms: `[ANDROID / IOS / BOTH]`
- Flutter channel/version: `[VERSION]`
- State management: `[GETX / PROVIDER / RIVERPOD / BLOC / OTHER]`
- Architecture: `[FEATURE-FIRST MVC / CLEAN / MVVM / OTHER]`
- Backend: `[BACKEND / BaaS / NONE]`
- Data storage: `[LOCAL / REMOTE / BOTH]`
- Environments: `[DEV / STAGING / PROD]`

## Definition of done

A feature is not done merely because its primary screen appears. It is done when:
- Acceptance criteria are met.
- Loading, empty, error and edge states are handled.
- Validation and permissions are handled.
- Relevant tests pass.
- Accessibility and responsive layout have been checked.
- Analytics/logging requirements are implemented without leaking sensitive data.
- Code is reviewed and documented where necessary.
- No known blocker remains.

## License

Choose a license before publishing this repository. If you intend to keep it private, document internal usage and ownership rules.
