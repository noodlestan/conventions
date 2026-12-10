# Conventions: Convention Packages

Meta-conventions for authoring, composing, scaffolding, and validating convention packages.

## Recommended Reading

Agents SHOULD scan these files when authoring or reviewing a convention package:

- `art/index.md` — the package entry point and rule index.
- `art/src/ownership.md` — ownership and package boundaries.
- `art/src/composition.md` — extension and reference dependencies.
- `art/src/authoring.md` — package and document authoring.
- `art/src/validation.md` — structural and policy validation.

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

## Records Management

- **Package:** `_records/package.art`
- **Deployment:** `_records/npm-deployment.art`

## Operating Instructions: Verification

Run from this package directory:

```bash
npm run ci
```
