# Conventions: Project Package

Project-owned conventions for connecting a package to its owning project,
recording its location and lifecycle, and composing project context with
application or library behavior.

## Recommended Reading

Agents SHOULD scan these files when creating or maintaining a project-owned
package:

- `art/index.md` — the project-package rule index.
- `art/src/ownership.md` — project ownership and relationship fields.
- `art/src/location.md` — package path and project integration.
- `art/src/lifecycle.md` — lifecycle and planning ownership.
- `art/src/behavior.md` — project context versus application or library policy.
- `_records/package.art` — package identity and dependency semantics.

## Package Layout

```
_guide.md                    — package overview and layout
_records/                    — package and deployment records
art/index.md                 — terse convention index
art/src/{group}.md           — expanded convention groups
README.md                    — consumer installation and usage
CHANGELOG.md                 — released versions
LICENSE-MIT                 — package license
package.json                — package metadata
```

## Dependencies

This package extends concrete package conventions and references repository,
guide, README, license, NPM manifest, application, and library conventions.
Those packages retain ownership of their generic and behavior-specific rules;
this package adds project ownership and lifecycle context only.

## Records Management

- **Package:** `_records/package.art`
- **Deployment:** `_records/npm-deployment.art`
- **Owning project resources:** the project and repository records that the
  package record names.

## Operating Instructions: Verification

Run from this package directory:

```bash
npm run ci
```
