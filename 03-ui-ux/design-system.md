# Design System

> Replace these placeholders with approved tokens from the design source. Do not invent production brand values here.

## Brand
- Product name: `[NAME]`
- Logo / assets: `[LINK]`
- Brand personality: `[TRAITS]`

## Color tokens
| Token | Value | Usage |
|---|---|---|
| `color.primary` | `[HEX]` | Primary actions |
| `color.secondary` | `[HEX]` | Secondary emphasis |
| `color.background` | `[HEX]` | Main background |
| `color.surface` | `[HEX]` | Cards and surfaces |
| `color.text.primary` | `[HEX]` | Main text |
| `color.text.secondary` | `[HEX]` | Supporting text |
| `color.success` | `[HEX]` | Success |
| `color.warning` | `[HEX]` | Warning |
| `color.error` | `[HEX]` | Error |
| `color.border` | `[HEX]` | Dividers and outlines |

Check contrast for text and interactive elements.

## Typography
| Style | Font / weight | Size / line height | Usage |
|---|---|---|---|
| Display | `[TOKEN]` | `[VALUE]` | `[USAGE]` |
| Heading | `[TOKEN]` | `[VALUE]` | `[USAGE]` |
| Body | `[TOKEN]` | `[VALUE]` | `[USAGE]` |
| Caption | `[TOKEN]` | `[VALUE]` | `[USAGE]` |

## Spacing and shape
- Base spacing unit: `[4 / 8 / OTHER]`
- Radius tokens: `[VALUES]`
- Elevation / shadow: `[TOKENS]`
- Breakpoints: `[VALUES]`

## Components
Document variants, states, usage and accessibility for:
- Buttons
- Text fields
- Dropdowns and selectors
- Cards
- Dialogs and bottom sheets
- Navigation
- Loading indicators
- Empty and error views
- Lists and tables

## Flutter implementation mapping
| Design token / component | Flutter implementation | File |
|---|---|---|
| `[TOKEN]` | `[ThemeData / ColorScheme / TextTheme / Widget]` | `[PATH]` |

## Governance
- Token changes require design review.
- Avoid raw color and spacing values in feature screens when tokens exist.
- Document exceptions and their reasons.
