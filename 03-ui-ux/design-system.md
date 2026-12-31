# Mobile Design System

This document defines how a project creates and maintains a coherent design system. Record actual approved values in the project profile; do not invent brand colors or typography.

## Token layers
1. **Primitive tokens:** raw palette, spacing, typeface, radii and elevation values.
2. **Semantic tokens:** purpose-based roles such as `surface`, `onSurface`, `primary`, `onPrimary`, `error`, `outline`, `success` and `warning`.
3. **Component tokens:** button height, input radius, card padding, navigation item size and state styling.

Prefer semantic tokens in widgets. Avoid scattering raw hex colors, arbitrary padding and one-off radii.

## Required token groups
| Group | Examples |
|---|---|
| Color | primary, secondary, surface, background, text, outline, error, success, warning |
| Typography | display, headline, title, body, label; size, weight and line height |
| Spacing | consistent base scale for compact, standard and spacious gaps |
| Shape | small, medium, large and full/circular roles |
| Elevation | surface levels and overlays appropriate to platform |
| Motion | duration, easing, transition and reduced-motion alternatives |
| Breakpoints | compact, medium and expanded layout classes |
| Component | control height, touch area, padding, icon size and state styling |

## Theme requirements
- Support light and dark appearance when required.
- Maintain readable contrast for text, icons and control boundaries.
- Use semantic colors consistently; status must not rely on color alone.
- Distinguish disabled, pressed, focused, selected and error states.
- Support system text scaling and localization.
- Keep platform-specific adaptations explicit.

## Reusable components
Build components around repeated product behavior, not every visual fragment. A shared component needs a clear API, documented states, accessibility semantics and tests when behavior is non-trivial.

## Project design-system record
- Brand direction: [APPROVED DIRECTION]
- Primary and semantic colors: [TOKEN REFERENCES]
- Typography: [FONT AND TYPE SCALE]
- Spacing / shape / elevation / motion: [APPROVED VALUES]
- Themes: [LIGHT / DARK / SYSTEM]
- Platform differences: [IOS / ANDROID]
- Owner and last review: [OWNER / DATE]

Placeholders are not approved decisions.
