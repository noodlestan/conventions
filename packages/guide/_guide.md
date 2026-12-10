# Conventions: Guide

Define guide headings and the minimum operational content for repositories,
projects, and packages.

## Recommended Reading

Agents SHOULD scan these files when creating or maintaining a guide:

- `art/index.md` — the package entry point and rule index.
- `art/src/identity.md` — guide headings and record-derived identity.
- `art/src/navigation.md` — reading order, layout, records, knowledge, and convention references.
- `art/src/operations.md` — workflows, setup, and verification.
- `_records/package.art` — this package's identity and dependencies.
- `_records/repository.art` — the governed repository record.
- `_records/project.art` — the governed project record.
- `{package}/_records/package.art` — the governed concrete package record.

## Package Layout

```
_guide.md                    — package overview and layout
_records/                    — package and deployment records
art/index.md                 — terse convention index
art/src/{group}.md           — expanded convention groups
README.md                    — consumer installation and usage
CHANGELOG.md                 — released versions
LICENSE-MIT                  — package license
package.json                 — package metadata
```

## Dependencies

This package extends `@noodlestan/conventions-package` and consumes the
repository, project, and package record conventions. It defines guide content
only; README, license, manifest, knowledge, repository layout, and
application/library rules remain owned by their respective convention packages.

## Records Management

- **Package:** `_records/package.art`
- **Deployment:** `_records/npm-deployment.art`
- **Repository:** `{repository}/_records/repository.art`
- **Project:** `{project}/_records/project.art`
- **Concrete Package:** `{package}/_records/package.art`

## Operating Instructions: Verification

Run from this package directory:

```bash
npm run ci
```
