---
name: laravel-backend-engineering
description: "Develop, review, and maintain Laravel applications using framework conventions, secure validation, clear architecture, and reliable data handling."
---
# Laravel Backend Engineering

Use this skill when working in a Laravel repository. First inspect the Laravel version, PHP version, routes, models, migrations, controllers, policies, tests, and project conventions. Follow the installed version's APIs rather than assuming the latest framework behavior.

## Development workflow
1. Trace the requested feature through route, middleware, controller/action, validation, domain logic, model, database, and response.
2. Keep controllers focused. Use Form Requests for non-trivial validation and policies/gates for authorization.
3. Use Eloquent relationships and query builder appropriately; avoid N+1 queries and unbounded result sets.
4. Create migrations that are reversible where practical. Consider indexes, foreign keys, nullability, defaults, and existing data.
5. Use transactions for multi-step writes that must succeed or fail together.
6. Add feature and unit tests for normal, invalid, unauthorized, boundary, and failure cases.

## Security
- Validate all untrusted input on the server.
- Enforce authorization for every protected resource; authentication alone is not authorization.
- Use CSRF protection for browser sessions, safe mass-assignment rules, output escaping, and parameterized queries.
- Store secrets in environment configuration; never commit credentials.
- Avoid leaking stack traces, tokens, personal data, or internal identifiers in user-facing errors.
- Apply rate limiting and safe file-upload validation where relevant.

## Quality
Follow repository naming and architecture. Do not introduce packages without justification. Run the relevant test suite, formatter, and static checks when available. Report commands run and any checks not run. Do not claim production readiness without deployment, configuration, and security review.


## Skill maintenance handoff
When the user explicitly asks to improve, expand, audit, repair, or version this skill, use the `skill-engineer-upgrader` workflow if it is available. Inspect the actual skill files, propose or implement focused changes according to the user's authorization, validate the package, and report what was genuinely tested. Do not modify skill files during ordinary use unless the user asks.
