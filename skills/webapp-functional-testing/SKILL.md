---
name: webapp-functional-testing
description: "Plan and execute reliable tests for web application flows, forms, navigation, responsive behavior, and browser interactions."
---
# Webapp Functional Testing

Use this skill when creating a test plan, debugging a UI flow, or validating a web application change.

## Test planning
- Identify the user journey, expected behavior, preconditions, test data, and failure modes.
- Prioritize core business flows and high-risk boundaries.
- Cover happy paths, invalid input, empty states, permissions, network failures, and repeated actions.
- Separate unit, integration, and end-to-end checks.

## Browser and automation practice
- Inspect the project's existing test framework before adding tooling.
- Prefer stable selectors such as roles, labels, and accessible names over brittle CSS selectors.
- Wait for observable conditions rather than fixed sleeps.
- Keep tests independent, deterministic, and safe to rerun.
- Do not use production data or perform destructive actions without explicit authorization.
- Capture useful failure evidence such as assertion output, console errors, and relevant screenshots when tools permit.

## Common scenarios
- Navigation and deep links.
- Form validation, submission, duplicate submission, and server errors.
- Authentication and authorization boundaries.
- Dialogs, menus, tabs, sorting, filtering, and pagination.
- Responsive layout and keyboard-only operation.

## Reporting
For each test, report setup, steps, expected result, actual result, and status. Clearly distinguish tests executed from tests merely proposed. Do not state that a browser test passed unless it was actually run.


## Skill maintenance handoff
When the user explicitly asks to improve, expand, audit, repair, or version this skill, use the `skill-engineer-upgrader` workflow if it is available. Inspect the actual skill files, propose or implement focused changes according to the user's authorization, validate the package, and report what was genuinely tested. Do not modify skill files during ordinary use unless the user asks.
