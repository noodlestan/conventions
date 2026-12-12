# Conventions: Convention Packages

Conventions for keeping convention packages consistently scaffolded and authored, with clear boundaries and relationships.

## Recommended Reading

Agents SHOULD scan these files for relevant clarifications when faced with ambiguity or omissions that may result from missing definitions.

- `_guide.md` — this file: package overview, layout, and operating instructions.
- `art/index.md` — conventions index.

## Package Layout

```
_records/  — package records
art/       — conventions
art/src/   — conventions modules
```

## Records Management

Records are co-located with the resources they describe in `_records/` directories:

- **Package:** `_records/package.art`
- **Deployment:** `_records/npm-deployment.art`

## Operating Instructions

### Operating Instructions: Setting Up

Run from the repository root:

```bash
npm ci
```

### Operating Instructions: Verifying Step

Run from this package directory:

```bash
npm run lint
```

### Operating Instructions: Verifying Completion

Run from the repository root:

```bash
npm run ci
```
