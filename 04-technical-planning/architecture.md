# Technical Architecture

## 1. Project profile
- Flutter version: `[VERSION]`
- Dart version: `[VERSION]`
- State management: `[CHOICE]`
- Architecture style: `[CHOICE]`
- Platforms: `[ANDROID / IOS / WEB / DESKTOP]`
- Backend: `[SYSTEM]`
- Local database: `[DATABASE]`
- Environments: `[DEV / STAGING / PROD]`

## 2. Architecture goals
- Maintainability:
- Testability:
- Performance:
- Offline behavior:
- Security:
- Team familiarity:

## 3. High-level architecture
Describe the flow from UI to business logic to data sources. Include a diagram if useful.

Example conceptual flow:
`View → Controller / ViewModel → Repository → Remote API / Local Data Source`

Adapt this to the selected architecture. Do not add layers without a reason.

## 4. Feature boundaries
| Feature | UI | State / logic | Data access | Models |
|---|---|---|---|---|
| `[FEATURE]` | `[PATH]` | `[PATH]` | `[PATH]` | `[PATH]` |

## 5. State management
Document state ownership, reactive vs non-reactive state, navigation, dependency injection, error propagation, lifecycle and disposal.

## 6. Data flow
Document request, parsing, validation, persistence, cache and UI update flows.

## 7. Offline and synchronization (if applicable)
- Local source of truth:
- Cache policy:
- Queue model:
- Retry and backoff:
- Conflict resolution:
- Idempotency:
- Sync status:
- User-visible failure handling:

## 8. Security
- Authentication:
- Authorization:
- Secure token storage:
- Transport security:
- Sensitive data handling:
- Logging and redaction:
- Certificate / device considerations:
- Threats and mitigations:

## 9. Observability
- Crash reporting:
- Logs:
- Analytics:
- Performance monitoring:
- Alert ownership:

## 10. Architecture decisions
Record significant decisions in `04-technical-planning/adr/`.

## 11. Trade-offs and risks
| Decision / risk | Benefit | Cost / downside | Mitigation |
|---|---|---|---|
| `[ITEM]` | `[BENEFIT]` | `[COST]` | `[MITIGATION]` |
