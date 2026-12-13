---
name: emil-motion-interactions
description: "Design and implement purposeful motion, transitions, and micro-interactions that make interfaces feel responsive without harming usability."
---
# Motion and Micro-interactions

Use this skill when adding animation, transitions, hover feedback, menu motion, dialogs, toggles, or other interface feedback.

## Motion principles
- Motion must communicate state, hierarchy, continuity, or feedback; do not animate solely for decoration.
- Keep essential actions immediate. Avoid long delays and motion that blocks input.
- Use consistent durations and easing. Short feedback transitions are generally faster than large spatial transitions.
- Animate transform and opacity where possible; avoid expensive layout-triggering animation when practical.
- Preserve continuity: elements should appear to come from or move toward a meaningful origin.

## Interaction coverage
Consider hover, focus, pressed, selected, expanded, collapsed, loading, success, and error states. Use clear state changes for menus, tabs, accordions, toggles, and dialogs. Ensure controls remain usable with keyboard and touch.

## Accessibility and implementation
- Respect `prefers-reduced-motion`; provide a reduced or no-motion alternative.
- Never communicate status through motion or color alone.
- Do not remove focus indicators or trap focus incorrectly.
- Use the project's existing animation tools before adding dependencies.
- Avoid animating large page regions unnecessarily and test on lower-powered devices when possible.

## Verification
Test rapid repeated interactions, interrupted transitions, viewport changes, keyboard use, and reduced-motion settings. Confirm that animation does not cause layout shift or hide content.


## Skill maintenance handoff
When the user explicitly asks to improve, expand, audit, repair, or version this skill, use the `skill-engineer-upgrader` workflow if it is available. Inspect the actual skill files, propose or implement focused changes according to the user's authorization, validate the package, and report what was genuinely tested. Do not modify skill files during ordinary use unless the user asks.
