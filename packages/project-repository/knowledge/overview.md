# Overview: Project Repository Conventions

**Purpose:** Identify principles and dependencies of this conventions package.

## Principles

- A project should have one authoritative record in its home repository.
- Project and repository records should be visible together at the root.
- A repository README should show what the project contains.
- Planning homes and ownership should be stated, not inferred.
- Specialized rules should add to the repository baseline, not restate it.

## Dependencies

- **Extends** `@noodlestan/conventions-repository` — inherits and overrides the repository rules.
- **Extends** `@noodlestan/conventions-package` — inherits the concrete package scaffold.
- **Requires** `@noodlestan/conventions-knowledge` — requires the owned knowledge core.
- **Requires** `@noodlestan/conventions-npm-manifest` — project-hosting repositories use NPM packages.
