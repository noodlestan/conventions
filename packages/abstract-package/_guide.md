# Conventions: Abstract Package

Stack-neutral conventions for defining and composing any package-shaped unit.

## Recommended Reading

Agents SHOULD scan these files when defining package-shaped units:

- `art/index.md` — the package entry point and rule index.
- `art/src/scope.md` — abstract package scope and unit distinctions.
- `art/src/composition.md` — extension, references, and dependency semantics.
- `art/src/neutrality.md` — stack-neutral applicability.
- `art/src/validation.md` — ownership and dependency validation.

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
