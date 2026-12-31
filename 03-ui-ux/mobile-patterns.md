# Mobile UX and UI Patterns

Use patterns to reduce user effort, not as templates to apply without context.

## Navigation
- Choose top-level destinations based on recurring user jobs.
- Keep primary destinations limited and labels specific.
- Make the current destination visible.
- Preserve tab state where expected.
- Define system Back, in-app Back, close, deep-link and re-entry behavior.
- Avoid a drawer as default primary navigation on compact phones when a simpler navigation bar fits.

## Onboarding and authentication
- Explain value in context; avoid forced feature tours.
- Make optional onboarding skippable.
- Ask permissions only when the user reaches a feature that needs them.
- Explain why a permission is needed and what still works if declined.
- Use appropriate keyboard, autofill and input behavior.
- Preserve values after validation/network errors; provide session-expiry recovery.

## Forms and validation
- Use persistent labels; placeholders are examples, not labels.
- Group fields logically and minimize required input.
- Choose correct keyboard and autofill hints.
- Validate at a useful time and explain how to fix errors.
- Keep entered data when submission fails.
- Mark required/optional fields and prevent duplicate submissions.

## Lists, search and filtering
- Make row targets large and separate primary from secondary actions.
- Provide useful empty and no-results states.
- Explain active filters; preserve query and scroll position on return.
- Use incremental loading for large collections.

## Feedback, sheets and destructive actions
Every meaningful action receives timely status, completion, warning or error feedback. Use specific messages with a next step. Use a modal only for a focused task that benefits from interruption; provide a clear dismiss route and avoid modal stacking. Name destructive consequences explicitly and offer undo when safe, otherwise deliberate confirmation.
