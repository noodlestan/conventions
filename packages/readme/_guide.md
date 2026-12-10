# Conventions: README

README conventions for identifying a repository, project, package, or application
and helping readers adopt it.

## Recommended Reading

Agents SHOULD scan these files when authoring a governed README:

- `art/index.md` — the package entry point and rule index.
- `art/src/identity.md` — README identity and record-derived introduction.
- `art/src/adoption-links.md` — adoption, contents, and authoritative links.
- `art/src/development-license.md` — development and license presentation.
- `_records/package.art` — this package's identity and dependencies.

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
