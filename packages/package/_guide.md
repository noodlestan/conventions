# Conventions: Package

Concrete package-record conventions for naming and describing package-shaped
units.

## Recommended Reading

Agents SHOULD scan these files when creating or maintaining a concrete package:

- `art/index.md` — the package entry point and rule index.
- `art/src/package-record.md` — package record identity and authoritative fields.
- `_records/package.art` — this package's own package record.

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
