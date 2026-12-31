# Test Cases

## Test case template
### TC-001 — `[TEST NAME]`
- Related story / requirement: `[ID]`
- Type: `Unit / Widget / Integration / Manual / API`
- Priority: `High / Medium / Low`
- Preconditions:
- Test data: `[SYNTHETIC DATA]`

| Step | Action | Expected result |
|---|---|---|
| 1 | `[ACTION]` | `[RESULT]` |

- Actual result:
- Status: `Not run / Pass / Fail / Blocked`
- Build / environment:
- Evidence:
- Tester:
- Date:

## Coverage categories
### Functional
- Happy path
- Invalid input
- Boundary values
- Duplicate action
- Role and permission behavior

### Network
- Offline
- Slow connection
- Timeout
- Server error
- Unauthorized / expired session
- Partial response

### Persistence and sync
- App restart
- Cache consistency
- Duplicate queue prevention
- Retry
- Conflict resolution
- Interrupted synchronization

### UI and device
- Small and large screens
- Orientation if supported
- Keyboard and focus
- Text scaling
- Screen reader
- Permission denied
- Background / resume

### Security and privacy
- Sensitive data not logged
- Session handling
- Secure storage
- Access control
- Data deletion behavior

## Automation strategy
Prioritize unit tests for business logic and parsing, widget tests for important UI behavior, and integration tests for critical end-to-end journeys. Keep manual exploratory testing for device-specific and usability issues.
