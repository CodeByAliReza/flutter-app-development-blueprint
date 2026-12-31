# Flutter UI Implementation Guidelines

Translate approved design decisions into the project's existing Flutter architecture. Do not introduce a state-management package, navigation library or architecture without approval.

## Inspect first
Check Flutter/Dart versions, theme setup, routing, state management, reusable widgets, localization, accessibility and tests. Follow project conventions.

## Widget composition
- Keep screen widgets focused on layout and presentation.
- Extract repeated or independently meaningful UI into reusable widgets.
- Avoid giant build methods and deeply nested conditional trees.
- Use const constructors where possible.
- Add stable keys when tests or state restoration need them.
- Avoid abstractions for one-off markup without a clear benefit.

## Theme and tokens
Use ThemeData, ColorScheme, TextTheme and project-owned semantic tokens. Avoid raw colors, arbitrary spacing and duplicated text styles. Verify component states in light and dark themes.

## Layout and accessibility
Use SafeArea, MediaQuery, LayoutBuilder and constraints intentionally. Handle keyboard insets and scroll-to-field behavior. Use Semantics where standard widgets are insufficient. Provide labels, focus order and alternatives to custom gestures.

## State and performance
Render loading, empty, error, offline and success states explicitly. Avoid expensive work in build methods. Use lazy builders for large collections, size/cache images appropriately and dispose owned resources. Do not treat optimistic UI as server confirmation.

## Verification
Run the project's formatter, analyzer and relevant tests. Inspect rendered UI on emulator/device and record device sizes, themes, text scale and flows checked. Never claim visual verification without rendering and inspection.
