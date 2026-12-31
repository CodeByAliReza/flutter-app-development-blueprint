# Mobile UI/UX Engineering Knowledge Base

This directory is the practical mobile product-design reference for Flutter, Android and iOS work. It contains original guidance synthesized from the upstream projects in [source-repositories.md](source-repositories.md); it does not mirror their full repositories.

## Start here
1. Read [design-workflow.md](design-workflow.md) before creating or redesigning a flow.
2. Use [design-foundations.md](design-foundations.md) for hierarchy and product principles.
3. Use [design-system.md](design-system.md) to record approved project tokens, and [design-system-guidance.md](design-system-guidance.md) to understand how to structure them.
4. Read [platform-guidelines.md](platform-guidelines.md) before iOS/Android interaction decisions.
5. Use [mobile-patterns.md](mobile-patterns.md) for navigation, forms and common flows.
6. Use [ui-states.md](ui-states.md) for loading, empty, error, offline and recovery states.
7. Use [accessibility.md](accessibility.md) and [adaptive-layout.md](adaptive-layout.md) for quality requirements.
8. Use [flutter-ui-implementation.md](flutter-ui-implementation.md) to implement approved decisions.
9. Use [ui-ux-audit.md](ui-ux-audit.md) to review existing screens and flows.

## Existing project documents
- [design-guidelines.md](design-guidelines.md) — concise project-wide principles.
- [design-system.md](design-system.md) — existing project token record; fill placeholders only with approved values.
- [screen-inventory.md](screen-inventory.md) — screen inventory.

## Agent entry point
The portable Agent Skill is at [mobile-uiux-engineer/SKILL.md](../.agents/skills/mobile-uiux-engineer/SKILL.md). The root [AI-INSTRUCTIONS.md](../AI-INSTRUCTIONS.md) routes agents to this knowledge base.

## Quality rule
A screen is not complete when its happy path looks good. It needs a clear user goal, coherent hierarchy, platform-appropriate behavior, accessible controls, adaptive layout, applicable system states and a verifiable recovery path.

These documents are original project guidance, not a substitute for current official Apple, Android, Flutter or WCAG documentation. Verify version-dependent behavior against official sources.
