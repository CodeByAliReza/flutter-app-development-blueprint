# QA Checklist

## Build and environment
- [ ] Correct app ID, version and environment.
- [ ] Correct API base URL and configuration.
- [ ] No debug-only behavior in release.
- [ ] Signing and permissions reviewed.
- [ ] Build installs and launches on target devices.

## Functional
- [ ] MVP user journeys pass.
- [ ] Validation and boundary cases pass.
- [ ] Navigation and back behavior pass.
- [ ] Authentication and authorization pass.
- [ ] Empty, loading, success and error states pass.
- [ ] Duplicate actions are prevented where necessary.

## Network and data
- [ ] Offline behavior verified where applicable.
- [ ] Timeout and retry behavior verified.
- [ ] Data persists correctly after restart.
- [ ] Sync and conflict behavior verified.
- [ ] No unexpected data loss or duplication.

## UI and accessibility
- [ ] Approved designs followed.
- [ ] Responsive layouts checked.
- [ ] Text scaling and localization checked.
- [ ] Contrast and touch targets checked.
- [ ] Screen-reader labels and focus behavior checked.

## Performance and stability
- [ ] No known crash on critical paths.
- [ ] Startup and key interactions measured.
- [ ] Large lists and images handled efficiently.
- [ ] Memory and lifecycle behavior reviewed.
- [ ] Battery / background behavior considered.

## Privacy and security
- [ ] Secrets absent from repository and logs.
- [ ] Sensitive storage reviewed.
- [ ] Permissions are necessary and explained.
- [ ] Privacy disclosures match actual data practices.
- [ ] Data deletion and account removal flows verified where applicable.

## Release decision
- Open blocker / critical bugs:
- Known accepted issues:
- Test summary:
- QA owner:
- Product owner:
- Decision: `Go / No-Go`
- Date:
