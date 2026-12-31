# Build and Release Checklist

## Before building
- [ ] Release branch / tag prepared.
- [ ] Version and build number updated.
- [ ] Changelog and release notes prepared.
- [ ] Production configuration verified.
- [ ] API endpoints and feature flags verified.
- [ ] Secrets supplied through secure CI / local configuration.
- [ ] Tests and static analysis pass.
- [ ] No debug banners, test accounts or mock data remain.

## Android
- [ ] Application ID verified.
- [ ] Signing configuration verified securely.
- [ ] Permissions reviewed.
- [ ] App Bundle generated if required.
- [ ] Install and upgrade tested.
- [ ] Deep links and notifications tested if used.

## iOS (if applicable)
- [ ] Bundle identifier verified.
- [ ] Signing and provisioning verified.
- [ ] Entitlements and permissions reviewed.
- [ ] Archive and upload validated.
- [ ] Install and upgrade tested.

## Artifact record
| Field | Value |
|---|---|
| Version | `[X.Y.Z]` |
| Build number | `[N]` |
| Commit | `[HASH]` |
| Environment | `Production` |
| Artifact location | `[SECURE LINK]` |
| Build date | `[DATE]` |
| Built by | `[NAME / CI]` |

## Rollback / hotfix plan
Describe how to disable a feature, revert a backend change, or publish a hotfix. Mobile app rollback may not be immediate; plan compatible backend behavior.
