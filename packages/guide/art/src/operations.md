# Conventions: Guide / Operations

**Purpose:** Give agents repeatable setup, workflow, and validation instructions.

**Description:** Applicable workflow references, canonical setup commands, focused checks, and completion-level verification.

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
