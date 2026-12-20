# Overview: Project Package Conventions

**Purpose:** Identify principles and dependencies of this conventions package.

## Principles

- A project-owned package should name its owner in its own record.
- A planning package with its own roadmap and/or backlog carries its project record at its package root, with a minimal `package.json` linkage manifest.
- A project-owned package should be discoverable at its recorded path.
- Project ownership should be visible in guides and READMEs.
- Behavior rules should stay with the packages that own them.

## Dependencies

- **Requires** `@noodlestan/conventions-npm-manifest` — provides NPM manifest conventions selected for this project scaffold.
- **Extends** `@noodlestan/conventions-package` — inherits the package conventions.
