# Conventions: NPM Manifest

NPM-specific rules for producing `package.json` files from repository and
package records.

This package owns manifest authoring rules. Commons Peer owns deterministic
validation of record, manifest, and dependency-set consistency.

## Recommended Reading

Agents SHOULD scan these files when creating or reviewing a manifest:

- `art/index.md` — the package entry point and rule index.
- `art/src/record-derived-fields.md` — authoritative record-to-manifest values.
- `art/src/manifest-fields.md` — field placement, key order, dependencies, and
  published files.
- `_records/package.art` — this package's identity and dependencies.
- `$OPS/knowledge/design/npm-manifests.md` — authoritative field, ordering, and
  pinning policy.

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

## Records Management

- **Package:** `_records/package.art`
- **Deployment:** `_records/npm-deployment.art`

## Operating Instructions: Verification

Run from this package directory:

```bash
npm run ci
```
