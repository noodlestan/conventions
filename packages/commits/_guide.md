# Commits Conventions

Commit conventions for Noodlestan.

## Recommended Reading

- `_guide.md` — this file: overview, layout, and operating instructions.
- `art/commits.art` — convention entry point.

## Package Layout

```
_records/ — package and deployment records
art/commits.art — commit conventions entry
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
