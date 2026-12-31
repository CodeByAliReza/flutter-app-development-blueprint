# Dependencies and Tooling

## Runtime dependencies
| Package | Version constraint | Purpose | Alternative considered | Owner |
|---|---|---|---|---|
| `[PACKAGE]` | `[VERSION]` | `[PURPOSE]` | `[ALTERNATIVE]` | `[OWNER]` |

## Development dependencies
| Tool / package | Version | Purpose |
|---|---|---|
| Flutter SDK | `[VERSION]` | Framework |
| Dart SDK | `[VERSION]` | Language |
| Linter | `[VERSION]` | Static analysis |
| Test tooling | `[VERSION]` | Automated tests |

## Dependency review
Before adding a dependency:
- Is the functionality already available in Flutter or the project?
- Is the package maintained and compatible?
- Does its license fit the product?
- Does it add permissions, native code or security risk?
- Is the dependency necessary for the MVP?
- Is there a credible migration path?

## Environment and tooling
- IDE:
- JDK:
- Android Gradle Plugin:
- Gradle:
- Kotlin:
- Xcode:
- CI provider:
- Code generation:

## Upgrade policy
- Review changelogs and breaking changes.
- Upgrade in a dedicated, reviewable change.
- Run formatting, analysis, tests and platform builds.
- Avoid combining large framework upgrades with unrelated features.
