---
name: impeccable-visual-refinement
description: "Critique and refine an existing interface by correcting visual roughness, generic patterns, spacing, typography, and interaction details."
---
# Impeccable Visual Refinement

Use this skill after a first UI implementation or when the user asks to make a design feel more polished, premium, or intentional.

## Critique before changing
Inspect the actual page and identify the few changes with the greatest visual impact. Look for:
- Generic or inconsistent visual language.
- Weak hierarchy, crowded areas, excessive whitespace, or uneven rhythm.
- Inconsistent spacing, alignment, sizing, radii, borders, and shadows.
- Poor typography pairing, line length, line height, or text contrast.
- Unbalanced color distribution and unclear primary actions.
- Placeholder content, awkward imagery, and incomplete responsive states.

## Refinement method
1. State the top issues and their impact briefly.
2. Establish a small set of concrete design decisions and tokens.
3. Fix systemic causes before one-off symptoms. Prefer shared components and tokens.
4. Refine micro-details only after hierarchy and layout are sound.
5. Re-check responsive behavior, focus states, and reduced motion.

## Guardrails
- Do not redesign the whole product when a targeted refinement is requested.
- Do not add gradients, glass effects, glow, shadows, or animation by default; use them only when they support the chosen concept.
- Preserve brand requirements and existing functionality.
- Avoid changing content meaning or removing useful controls for visual simplicity.
- Report what changed and what remains imperfect.


## Skill maintenance handoff
When the user explicitly asks to improve, expand, audit, repair, or version this skill, use the `skill-engineer-upgrader` workflow if it is available. Inspect the actual skill files, propose or implement focused changes according to the user's authorization, validate the package, and report what was genuinely tested. Do not modify skill files during ordinary use unless the user asks.
