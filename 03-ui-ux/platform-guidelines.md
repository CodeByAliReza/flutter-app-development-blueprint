# iOS and Android Platform Guidelines

Share product logic and brand identity, but respect each platform's interaction grammar. Check current official Apple Human Interface Guidelines and Android/Material guidance before implementing release-specific behavior.

## Shared
- Make navigation, location, state and next action clear.
- Use familiar controls for familiar tasks.
- Keep system UI, safe areas and keyboards clear of essential content.
- Provide visible alternatives to gesture-only actions.
- Preserve user input during interruptions and recoverable failures.
- Use platform accessibility semantics, not visual imitation alone.

## iOS
- Respect safe areas, status bar, home indicator and system gestures.
- Use navigation stacks, tab bars, sheets, alerts, pickers and menus consistently with iOS expectations.
- Preserve swipe-back and expected dismissal behavior.
- Support Dynamic Type, VoiceOver, Reduce Motion and system appearance.
- Use platform-appropriate back, close and destructive-action conventions.

## Android
- Respect system bars, display cutouts, edge-to-edge insets and keyboard/IME behavior.
- Follow Material guidance for navigation bars/rails, app bars, dialogs, sheets, menus and inputs.
- Preserve system Back and predictive Back where supported.
- Support TalkBack, font scaling, contrast and system theme preferences.
- Use Android conventions for permissions and settings hand-offs.

## Cross-platform rule
Do not blindly copy an iOS control onto Android or vice versa. Reuse product structure and tokens where appropriate, while adapting navigation, system surfaces, back behavior, sheets, pickers, menus, haptics and accessibility semantics.

Confirm target OS versions, device classes, orientation and accessibility expectations. For version-dependent behavior, consult official documentation.
