# Conventions: Library

Library-specific additions to the concrete package scaffold for reusable,
published capabilities.

## Recommended Reading

Agents SHOULD scan these files when creating or maintaining a library:

- `art/index.md` — the library convention entry point.
- `_records/package.art` — the library package identity and dependencies.
- `README.md` — adoption guidance for library consumers.
- `packages/package/` — concrete package identity and purpose.
- `packages/npm-manifest/` — generic manifest fields and dependency pinning.

## Package Layout

```
_guide.md                    — package overview and layout
_records/                    — package and deployment records
art/index.md                 — terse convention index
art/src/{group}.md           — expanded convention groups
README.md                    — consumer installation and usage
CHANGELOG.md                 — released versions
LICENSE-MIT                 — package license
package.json                 — package metadata
```

## Dependency Boundary

This package extends the concrete package convention and references the guide,
README, license, knowledge, and NPM manifest conventions. It does not redefine
generic package identity, repository layout, documentation, licensing,
knowledge ownership, manifest fields, or application policy.

## Records Management

- **Package:** `_records/package.art`
- **Deployment:** `_records/npm-deployment.art`

## Operating Instructions: Verification

Run from the repository root:

```bash
npm run ci
```
