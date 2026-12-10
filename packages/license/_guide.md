# Conventions: License

The Noodlestan MIT license conventions for repository and package license files.

## Recommended Reading

Agents SHOULD scan these files when adding or reviewing a license:

- `art/index.md` — the package entry point and rule index.
- `art/src/license-files.md` — the two owned license-file formats and templates.
- `_records/package.art` — this package's identity and published files.

## Package Layout

```
_guide.md                    — package overview and layout
_records/                    — package and deployment records
art/index.md                 — terse convention index
art/src/license-files.md     — license-file formats and templates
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
