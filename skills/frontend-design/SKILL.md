---
name: frontend-design
description: "Design and implement distinctive, polished, production-minded web interfaces with strong visual identity and responsive layouts."
---
# Frontend Design

Use this skill when creating or redesigning a web page, landing page, dashboard, storefront, or reusable frontend component.

## Workflow
1. Establish the page purpose, audience, primary user action, content hierarchy, brand constraints, and target devices. If details are missing, make conservative assumptions and state them.
2. Inspect the existing repository before editing. Identify framework, routing, styling system, components, assets, and conventions. Preserve the existing stack unless a change is justified.
3. Define a coherent visual direction before coding: layout concept, spacing scale, typography roles, color tokens, surfaces, borders, elevation, and interaction states.
4. Build the real interface, not a static mockup. Use semantic HTML, reusable components, responsive behavior, and meaningful content.
5. Verify the result at narrow, medium, and wide viewport sizes. Check overflow, hierarchy, alignment, contrast, and empty/loading/error states.

## Visual quality principles
- Avoid generic template aesthetics. Choose a deliberate visual concept suited to the product and audience.
- Use a restrained, consistent design system. Define tokens rather than scattering arbitrary values.
- Prioritize readable typography, clear hierarchy, intentional whitespace, and aligned grids.
- Make the primary action visually clear without making every element compete for attention.
- Use real product context and relevant imagery; do not add decorative elements that weaken usability.
- Provide hover, focus, active, disabled, loading, success, and error states where relevant.
- Respect reduced-motion preferences and avoid animation that delays essential tasks.

## Implementation rules
- Reuse existing components and dependencies where practical; do not introduce a framework or library without need.
- Keep components understandable and appropriately sized. Separate data, presentation, and behavior when this improves maintainability.
- Use accessible names, labels, landmarks, and keyboard-operable controls.
- Do not invent API responses, business rules, product claims, or data. Mark placeholders clearly.
- After implementation, summarize files changed and tests or checks performed; disclose anything not verified.


## Skill maintenance handoff
When the user explicitly asks to improve, expand, audit, repair, or version this skill, use the `skill-engineer-upgrader` workflow if it is available. Inspect the actual skill files, propose or implement focused changes according to the user's authorization, validate the package, and report what was genuinely tested. Do not modify skill files during ordinary use unless the user asks.
