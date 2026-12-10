# Conventions: Repository

Root repository scaffold conventions extending the concrete package-record
conventions without prescribing a technology stack.

## Recommended Reading

Agents SHOULD scan these files when creating or maintaining a repository:

- `art/index.md` — the package entry point and rule index.
- `art/src/root-records.md` — root repository records and optional project relation.
- `art/src/root-scaffold.md` — root guide, README, license, planning, and knowledge locations.
- `art/src/root-alignment.md` — alignment across root resources and adopted conventions.
- `_records/repository.art` — the repository record described by these conventions.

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

This package extends `@noodlestan/conventions-package` for concrete package
identity and depends directly on `@noodlestan/conventions-conventions` for meta-validation.
It references guide, README, license, manifest, knowledge, project-repository,
application, and library conventions rather than defining their content.

## Records Management

- **Package:** `_records/package.art`
- **Deployment:** `_records/npm-deployment.art`
- **Repository:** `{repository}/_records/repository.art`

## Operating Instructions: Verification

Run from this package directory:

```bash
npm run ci
```
