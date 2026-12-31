# Mobile Accessibility

Accessibility is a product requirement. Verify against current WCAG guidance and native platform accessibility documentation.

## Semantics
- Every interactive control needs an accessible name, role and state.
- Group related controls and provide meaningful labels/hints.
- Screen-reader order should follow visual and task order.
- Hide purely decorative content from accessibility traversal.
- Announce important asynchronous changes without overwhelming users.
- Never rely on color, shape or position alone to communicate status.

## Touch and input
- Aim for at least 44×44 pt targets on iOS and 48×48 dp on Android, subject to current platform guidance.
- Avoid overlapping hit areas and provide separation between adjacent controls.
- Provide alternatives to complex gestures, dragging and swipe-only actions.
- Support keyboard navigation and external input where relevant.

## Visual accessibility
- Check text and meaningful non-text contrast in light and dark themes.
- Support system font scaling; reflow rather than clip essential content.
- Make focus, selected, disabled and error states visible.
- Respect Reduce Motion and avoid flashing or motion that blocks task completion.

## Forms
Associate labels and errors with fields. Avoid placeholder-only labels. Support autofill and accessible authentication. Explain validation in text and preserve input.

## Verification
Review with VoiceOver and TalkBack where possible, OS accessibility settings, large text, contrast checks, keyboard navigation and real device/emulator tests. Static scans are triage aids, not proof.
