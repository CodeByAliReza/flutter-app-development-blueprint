# Mobile UI/UX Design Workflow

## 1. Choose a mode
- **Shape:** clarify an incomplete brief and user problem.
- **Design:** create a new screen, flow or component.
- **Critique:** review existing UI without editing unless requested.
- **Refine:** improve visual craft while preserving behavior and identity.
- **Harden:** define edge cases, states, permissions and recovery.
- **Adapt:** support another platform, device class, orientation or locale.
- **Implement:** translate approved decisions into Flutter.
- **Audit:** inspect an existing app using evidence and severity.

## 2. Read the project
Read README, PROJECT-STATUS, AI-INSTRUCTIONS, current UI/UX docs and relevant code. Inspect existing tokens and components before proposing replacements.

## 3. Write a design frame
Document target user/context, goal/entry point, primary action, required information, success outcome, failure/offline/recovery paths, platform constraints and confirmed requirements versus assumptions.

## 4. Structure before styling
Decide information architecture, navigation, content hierarchy, component behavior, states, accessibility and adaptive behavior before decorative visual details.

## 5. Define visual direction
Use the existing design system. If absent, propose semantic tokens and a compact direction for approval. Avoid generic templates and unmotivated decoration.

## 6. Specify and implement
Use `templates/screen-specification.md`. Include content, hierarchy, components, interaction, states, validation, accessibility, responsive behavior and acceptance criteria. Follow the actual Flutter architecture and dependencies.

## 7. Verify and record
Check rendered UI, success and failure paths, keyboard, system insets, large text, dark mode, accessibility and supported device sizes. State what was not verified. Update screen inventory and design-system docs when durable decisions change. Do not mark a phase approved without owner approval.
