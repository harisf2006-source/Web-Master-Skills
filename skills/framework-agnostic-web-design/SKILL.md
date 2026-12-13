---
name: framework-agnostic-web-design
description: "Plan robust responsive web layouts, typography, color, components, content structure, SEO, and accessibility independently of frontend framework."
---
# Framework-Agnostic Web Design

Use this skill to design web experiences before or during implementation in any framework or plain HTML/CSS.

## Layout planning
- Define content priority and reading order before choosing columns.
- Use fluid containers, sensible maximum widths, consistent spacing, and grid/flex layouts suited to the content.
- Define breakpoints based on where the layout stops working, not device-brand lists.
- Prevent horizontal overflow and preserve comfortable touch targets.
- Consider long text, localization, empty data, and user-generated content.

## Typography and color
- Choose readable typefaces with reliable fallbacks.
- Establish a type scale, line heights, and measure appropriate to the content.
- Use semantic color roles and check contrast for text, controls, and focus indicators.
- Do not rely on color alone to convey meaning.

## Components and content
- Make controls recognizable and consistent.
- Use headings that describe content and maintain a logical hierarchy.
- Use labels, helper text, and validation messages that explain what users need to do.
- Design loading, empty, error, success, and disabled states.

## SEO and structure
- Use meaningful page titles, descriptions, headings, links, and semantic landmarks.
- Ensure important content is available in crawlable page output where applicable.
- Avoid duplicate titles, vague link text, and fabricated structured data.

Keep recommendations independent of a specific framework unless the user names one. When implementation is requested, adapt to the project's actual stack.


## Skill maintenance handoff
When the user explicitly asks to improve, expand, audit, repair, or version this skill, use the `skill-engineer-upgrader` workflow if it is available. Inspect the actual skill files, propose or implement focused changes according to the user's authorization, validate the package, and report what was genuinely tested. Do not modify skill files during ordinary use unless the user asks.
