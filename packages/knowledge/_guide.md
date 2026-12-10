# Conventions: Knowledge

Conventions for organising repository and package knowledge into discoverable,
owned, and reachable documents.

## Recommended Reading

Agents SHOULD scan these files when creating or reviewing knowledge:

- `art/index.md` — the package entry point and convention index.
- `art/src/knowledge-layout.md` — knowledge entry points and directory layout.
- `art/src/index-groups.md` — index groups and their boundaries.
- `art/src/core-documents.md` — overview, components, and principles.
- `art/src/design-ux.md` — design and UX document scope.
- `art/src/adrs.md` — architectural decision records.
- `art/src/reachability.md` — ownership and link completeness.

## Package Layout

```
_guide.md
_records/
art/index.md
art/src/{group}.md
README.md
CHANGELOG.md
LICENSE-MIT
package.json
```

## Records Management

- **Package:** `_records/package.art`
- **Deployment:** `_records/npm-deployment.art`

## Operating Instructions: Verification

Run from this package directory:

```bash
npm run ci
```
