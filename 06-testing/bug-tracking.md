# Bug Tracking

Use one record per reproducible defect. Link it to a test case, feature and build.

## Bug report template
### BUG-001 — `[SHORT TITLE]`
- Status: `New / Triaged / In progress / Fixed / Retest / Closed`
- Severity: `Blocker / Critical / Major / Minor / Trivial`
- Priority: `P0 / P1 / P2 / P3`
- Environment:
- App version / build:
- Device / OS:
- Related feature / story:

#### Summary
`[WHAT IS WRONG?]`

#### Steps to reproduce
1. `[STEP]`
2. `[STEP]`
3. `[STEP]`

#### Expected result
`[EXPECTED]`

#### Actual result
`[ACTUAL]`

#### Evidence
`[SCREENSHOT / VIDEO / LOG WITH SECRETS REDACTED]`

#### Impact and workaround
`[IMPACT]`

#### Owner and resolution
- Owner:
- Root cause:
- Fix:
- Regression tests:
- Retest result:

## Severity guide
- Blocker: release or core workflow cannot proceed.
- Critical: severe data loss, security, or core functionality failure.
- Major: important feature broken with limited workaround.
- Minor: non-critical defect with workaround.
- Trivial: cosmetic or low-impact issue.

Do not include credentials, tokens or real personal data in bug reports.
