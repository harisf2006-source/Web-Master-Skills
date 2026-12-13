---
name: web-design-guidelines
description: "Audit web interfaces for consistency, usability, semantic structure, responsive behavior, and implementation quality."
---
# Web Design Guidelines

Use this skill to review an existing website or frontend change and produce actionable findings.

## Audit sequence
1. Inspect the relevant routes, components, styles, and existing conventions.
2. Review visual hierarchy, alignment, spacing, typography, color usage, responsive behavior, and consistency.
3. Review interaction design: navigation, forms, buttons, dialogs, feedback, focus visibility, and error recovery.
4. Review semantic HTML, accessible names, landmarks, heading order, and keyboard behavior.
5. Review maintainability: duplicated styles, inconsistent tokens, unnecessary complexity, and fragile layout techniques.

## Finding format
For each finding provide: severity (critical/high/medium/low), location, observed issue, user impact, recommended fix, and how to verify it. Separate confirmed defects from possible risks. Include evidence from the code or rendered page where available.

## Prioritization
- Critical: blocks a core task, exposes data, or creates a serious accessibility barrier.
- High: major flow or responsive failure, misleading action, or repeated usability problem.
- Medium: noticeable inconsistency or friction with a practical workaround.
- Low: polish or minor maintainability improvement.

Do not fabricate test results. If browser inspection, device testing, or automated checks are unavailable, state that limitation and provide a manual verification checklist.


## Skill maintenance handoff
When the user explicitly asks to improve, expand, audit, repair, or version this skill, use the `skill-engineer-upgrader` workflow if it is available. Inspect the actual skill files, propose or implement focused changes according to the user's authorization, validate the package, and report what was genuinely tested. Do not modify skill files during ordinary use unless the user asks.
