# Contributing

Read product and architecture docs before changing boundaries. Keep pull requests focused and explain user impact.

- TypeScript is the default for product/business logic; Python stays isolated to voice workloads unless an ADR changes this.
- Validate external input and model output at boundaries.
- Keep provider SDKs behind adapters.
- Test permissions, tenant isolation, business rules, and failure paths.
- Never commit credentials, customer data, or production logs.
- Update docs when APIs, data, behavior, or operations change.

PRs should include summary, verification results, screenshots for material UI changes, migration notes, and security considerations. Suggested commit prefixes: feat, fix, docs, refactor, test, build, chore, security.
