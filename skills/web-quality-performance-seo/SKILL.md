---
name: web-quality-performance-seo
description: "Improve website performance, Core Web Vitals, technical SEO, reliability, and release quality using measurable evidence."
---
# Web Quality Performance and SEO

Use this skill when auditing a website before release or investigating slow pages, poor search visibility, or reliability issues.

## Performance review
- Measure before optimizing. Record the page, device/network conditions, tool, and result.
- Review Core Web Vitals: Largest Contentful Paint (LCP), Interaction to Next Paint (INP), and Cumulative Layout Shift (CLS).
- Inspect image dimensions and formats, responsive images, font loading, JavaScript payload, render-blocking resources, caching, and unnecessary requests.
- Prefer targeted changes with measurable user benefit. Avoid premature optimization.

## SEO review
- Check unique and descriptive titles and meta descriptions.
- Check semantic headings, crawlable links, canonical URLs where appropriate, robots directives, sitemap, and indexability.
- Review structured data only when it accurately represents visible page content.
- Check mobile usability, page status codes, redirects, and duplicate content.
- Do not promise ranking outcomes or invent analytics data.

## Reliability and release checks
- Review broken links, console errors, missing assets, form behavior, error handling, and fallback states.
- Check security headers and HTTPS configuration when evidence is available.
- Confirm responsive layouts, accessibility basics, and critical user journeys.
- Produce a prioritized issue list with evidence, user impact, proposed fix, and verification method.

If Lighthouse, browser tools, analytics, or production access are unavailable, explain what could not be measured and provide commands or manual steps for the user to run. Never fabricate scores or Core Web Vitals.


## Skill maintenance handoff
When the user explicitly asks to improve, expand, audit, repair, or version this skill, use the `skill-engineer-upgrader` workflow if it is available. Inspect the actual skill files, propose or implement focused changes according to the user's authorization, validate the package, and report what was genuinely tested. Do not modify skill files during ordinary use unless the user asks.
