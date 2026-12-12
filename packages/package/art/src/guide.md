# Conventions: Package / Guide

**Purpose:** Make the package guide predictable and actionable.

**Description:** Guide heading, navigation, and operating rules adopted by this package.

## Convention: Guide Heading

**Summary:** Use `# Guide: {Name}` for a repository or project guide, and use the governed package name when a package guide follows the package's established identity heading.

**Avoid:**

```md
# Notes
```

**Prefer:**

```md
# Guide: Art MD
```

## Convention: Record-Derived Identity

**Summary:** Copy the governed record's identity and purpose text into the guide without inventing a competing purpose.

**Avoid:**

```md
# Guide: Registry

> A general data project.
```

**Prefer:**

```md
# Guide: Registry

> Publish machine-consumable Noodlestan registry views as raw JSON endpoints.
```

## Convention: Recommended Reading

**Summary:** Start the guide's navigation with a `Recommended Reading` section that points to the guide, governing records, and relevant local references.

**Avoid:**

```md
## Recommended Reading

- `README.md`
```

**Prefer:**

```md
## Recommended Reading

- `_guide.md` — this file: system overview, layout, setup, verification.
- `_records/project.art` — the project record.
```

## Convention: Resource Layout

**Summary:** Show a concise layout that names only resources governed by the guide and explains each location's role.

**Avoid:**

```md
## Repository Layout

Everything is somewhere under the repository root.
```

**Prefer:**

```md
## Repository Layout

_guide.md — this file
_records/ — project and repository records
knowledge/ — repository knowledge
```

## Convention: Convention References

**Summary:** Link adopted convention indexes and defer their detailed rules instead of copying them into the guide.

**Avoid:**

```md
## Conventions

TypeScript uses strict types, explicit return types, and ...
```

**Prefer:**

```md
## Conventions

::READ `./node_modules/@noodlestan/conventions-typescript/art/index.md`
```

## Convention: Workflow References

**Summary:** List each applicable workflow with its canonical path and the outcome it organizes.

**Avoid:**

```md
## Workflows

Use the usual workflows.
```

**Prefer:**

```md
## Workflows

| Workflow / Path                                                        | Purpose                       |
| ---------------------------------------------------------------------- | ----------------------------- |
| **Planning Work** `$DOMAINS/work/workflows/planning-work/workflow.art` | Create and manage work items. |
```

## Convention: Setup Instructions

**Summary:** State the canonical setup command and where it must be run.

**Avoid:**

```md
## Operating Instructions: Setting Up

Install dependencies.
```

**Prefer:**

````md
## Operating Instructions: Setting Up

Run from the repository root:

```bash
npm ci
```
````

## Convention: Verification Instructions

**Summary:** Distinguish focused step verification from completion-level validation and state the command for each applicable level.

**Avoid:**

```md
## Operating Instructions

Run tests when finished.
```

**Prefer:**

````md
## Operating Instructions: Verifying Step

Run from this package directory:

```bash
npm run lint
```
````

## Operating Instructions: Verifying Completion

Run from the repository root:

```bash
npm run ci
```

```

```
