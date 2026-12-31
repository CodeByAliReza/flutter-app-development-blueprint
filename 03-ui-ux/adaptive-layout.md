# Adaptive and Responsive Mobile Layout

Design for the smallest supported phone first, then use additional space intelligently.

## Conditions to consider
Compact and large phones, portrait/landscape, split-screen, resizable windows, tablets/foldables when supported, keyboard/inset changes, large text, long translations and RTL.

## Layout rules
- Use constraints and available width, not assumptions about one device.
- Prevent horizontal overflow and clipped controls.
- Reflow content at larger text scales.
- Use wider layouts to improve grouping; do not simply stretch a phone layout.
- Consider navigation rail or multi-pane layouts only when they improve the task.
- Keep primary actions reachable and visible.
- Respect safe areas and system bars.

## Localization and RTL
- Avoid hardcoded text widths and concatenated sentences.
- Use locale-aware date, time, number and currency formatting.
- Mirror directional icons/layout where meaning requires it; do not mirror brand marks.
- Test long strings, mixed-direction text and translated errors.
- Ensure alignment, navigation and gestures work correctly in RTL.

## Verification matrix
Check the smallest supported phone, typical phone, large text, keyboard open, light/dark themes and RTL if supported. Add tablet, foldable and landscape checks when those are product targets.
