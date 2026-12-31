# Coding Guidelines

## General
- Follow the project's formatter and analyzer rules.
- Use meaningful names and small, cohesive functions.
- Keep functions focused and avoid deeply nested logic.
- Prefer composition over unnecessary inheritance.
- Avoid duplicate business rules.
- Handle errors explicitly.
- Do not leave debug prints or secrets in production code.
- Add comments to explain why, not restate what code does.

## Flutter and Dart
- Use `const` where appropriate.
- Keep widgets focused and extract reusable components when it improves clarity.
- Avoid expensive work in `build()`.
- Keep asynchronous lifecycle safety in mind.
- Dispose owned resources.
- Avoid force-unwrapping nullable values without a proven invariant.
- Use typed models rather than passing loosely structured maps through the app.
- Keep localization strings out of UI logic.
- Use semantic labels and accessible controls.

## Project architecture
Follow `04-technical-planning/architecture.md`. Do not mix patterns arbitrarily.

### GetX/MVC conventions (only if selected)
- Views: screen composition and presentation.
- Controllers: feature state and user interaction orchestration.
- Services / repositories: data access and integration.
- Models: typed data structures and serialization.
- Bindings: dependency registration and lifecycle.
- Shared widgets: reusable presentation components.

Keep controllers cohesive. Split a controller when it has multiple unrelated responsibilities, not merely to meet a fixed line count.

## API conventions
- Centralize network configuration.
- Use typed request/response models.
- Define consistent error mapping.
- Apply timeouts.
- Prevent duplicate submissions where necessary.
- Do not assume a request succeeded until its response is verified.

## Git conventions
Suggested branch names: `feature/short-description`, `fix/short-description`, `chore/short-description`, `release/x.y.z`.

Suggested commit format: `type(scope): short description`

Examples:
- `feat(auth): add email sign-in`
- `fix(sync): prevent duplicate queue entries`
- `test(profile): cover validation rules`

## Pull request checklist
- [ ] Scope is focused.
- [ ] No unrelated changes.
- [ ] Tests added or updated.
- [ ] Analysis and formatting pass.
- [ ] Screenshots / recording added for UI changes where useful.
- [ ] API or configuration changes documented.
- [ ] No secrets or personal data included.
- [ ] Reviewer can understand the change and its risks.
