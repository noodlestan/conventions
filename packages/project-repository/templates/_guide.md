# Guide: {Project Repository Name}

> {{Project Repository Name} purpose}

{{Project Repository Name} description}

## Recommended Reading

- `_guide.md`
- `art/index.md`

## Package Layout

_guide.md — repository overview and operations
_records/ — project and repository records
LICENSE-MIT — repository license
knowledge/ — repository knowledge
_roadmap/ — project roadmap
_backlog/ — project backlog
packages/ — hosted packages

## Records Management

- **Project:** `_records/project.art`
- **Repository:** `_records/repository.art`
- **Package:** `{package-path}/_records/package.art`
- **Deployments:** `{package-path}/_records/npm-deployment.art`

## Operating Instructions

### Operating Instructions: Setting Up

Run from the repository root:

```bash
npm ci
```

### Operating Instructions: Verifying Step

Run from the governed resource directory:

```bash
npm run lint
```

### Operating Instructions: Verifying Completion

Run from the repository root:

```bash
npm run ci
```
