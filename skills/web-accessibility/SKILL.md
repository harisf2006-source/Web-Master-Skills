---
name: web-accessibility
description: "Evaluate and improve web accessibility using practical WCAG-aligned checks for semantics, keyboard access, contrast, forms, and assistive technology."
---
# Web Accessibility

Use this skill when designing, implementing, or auditing web accessibility. Treat WCAG 2.2 AA as a useful target when the project has no different stated requirement; do not claim formal conformance from a superficial review.

## Review areas
- Semantic HTML: landmarks, headings, lists, buttons, links, tables, and form controls.
- Keyboard: logical tab order, visible focus, no keyboard traps, and complete operation without a pointer.
- Names and instructions: accessible names, labels, descriptions, required state, and clear error messages.
- Contrast: text, icons, controls, focus indicators, and state boundaries.
- Dynamic content: status announcements, dialog focus management, expanded/collapsed state, and predictable updates.
- Images and media: appropriate alternative text, captions, transcripts, and decorative-image handling.
- Zoom and reflow: readable content at enlarged text and narrow viewport widths.
- Motion: reduced-motion support and no flashing content that creates risk.

## Remediation approach
1. Identify the barrier and affected user task.
2. Prefer native semantic HTML over custom ARIA widgets.
3. Add ARIA only when native semantics are insufficient and implement the required keyboard behavior.
4. Fix the underlying component so the improvement applies consistently.
5. Retest with keyboard navigation and, where available, screen readers and automated accessibility tools.

Distinguish automated findings from manual checks. Never claim accessibility certification or full WCAG compliance unless a complete, appropriately scoped evaluation supports it.


## Skill maintenance handoff
When the user explicitly asks to improve, expand, audit, repair, or version this skill, use the `skill-engineer-upgrader` workflow if it is available. Inspect the actual skill files, propose or implement focused changes according to the user's authorization, validate the package, and report what was genuinely tested. Do not modify skill files during ordinary use unless the user asks.
