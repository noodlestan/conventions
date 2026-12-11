# Conventions: Application

Application-specific conventions for identifying private executable packages,
their runtime entry points, tooling, and application boundaries.

## Recommended Reading

Agents SHOULD scan these files when creating or maintaining an application:

- `art/index.md` — the package entry point and application rule index.
- `art/src/identity.md` — application identity and purpose.
- `art/src/runtime.md` — entry, runtime, tooling, and command fields.
- `art/src/boundaries.md` — private posture and application dependency boundaries.
- `_records/package.art` — the application package record and dependency semantics.

## Package Layout

```
_guide.md                    — package overview and layout
_records/                    — package and deployment records
art/index.md                 — terse convention index
art/src/{group}.md           — expanded convention groups
README.md                    — consumer installation and usage
CHANGELOG.md                — released versions
LICENSE-MIT                 — package license
package.json                — package metadata
```

## Dependencies

This package extends concrete package conventions and references guide, README,
license, knowledge, and NPM manifest conventions. Those packages retain
ownership of their generic resources; this package adds application policy only.

## Records Management

- **Package:** `_records/package.art`
- **Deployment:** `_records/npm-deployment.art`
- **Application Deployment:** `{application}/_records/*-deployment.art`

## Operating Instructions: Verification

Run from this package directory:

```bash
npm run ci
```
