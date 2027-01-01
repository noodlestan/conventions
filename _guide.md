# Guide: Conventions

> Host and manage the Noodlestan Conventions packages and its backlog.

A collection of convention packages written in Art, architecture for distributing conventions, and backlog of conventions and distribution tools.

## Recommended Reading

Agents SHOULD scan these files for relevant clarifications when faced with ambiguity or omissions that may result from missing definitions.

- `_guide.md` — this file: system overview, layout, setup, verification.
- `_backlog/_parking-lot.md` — short-term actionables, open questions, and blockers.
- `knowledge/index.md` — index of architecture documents, design documents, and ADRs.
- `knowledge/overview.md` — what this repository is, its benefits, definitions, and use cases.
- `knowledge/principles.md` — principles guiding design, distribution, and authoring.
- `knowledge/records/adr/` — architecture proposals and decisions that constrain planning.
- `packages/index.md` — inventory of conventions hosted in this repository.
- `knowledge/design/scripts.md` — how the package index is generated and verified.

## Repository Layout

```
_guide.md  — this file
_backlog/  — plans, instructions, reports
_records/  — records (packages, namespaces)
knowledge/ — overview, principles, design documents, ADRs
packages/  — convention package content
```

## Projects

| Project            | Guide                                   | Backlog |
| ------------------ | --------------------------------------- | ------- |
| Commits            | `packages/commits/_guide.md`            | `NONE`  |
| JSX                | `packages/jsx/_guide.md`                | `NONE`  |
| SCSS               | `packages/scss/_guide.md`               | `NONE`  |
| SolidJS            | `packages/solidjs/_guide.md`            | `NONE`  |
| TypeScript         | `packages/typescript/_guide.md`         | `NONE`  |
| TypeScript Testing | `packages/typescript-testing/_guide.md` | `NONE`  |

## Records Management

Records are co-located with the resources they describe in `_records/` directories:

- **Project:** `_records/project.art`
- **Repository:** `_records/repository.art`
- **Package:** `{package-path}/_records/package.art`
- **Deployments:** `{package-path}/_records/npm-deployment.art`

## Conventions

This repository follows strict conventions.

Read the convention indexes listed below and follow them when planning and executing work.

- `./node_modules/@noodlestan/conventions-conventions/art/index.md` — convention package rules.
- `./node_modules/@noodlestan/conventions-knowledge/art/index.md` — knowledge document rules.
- `./node_modules/@noodlestan/conventions-npm-manifest/art/index.md` — NPM manifest rules.
- `./node_modules/@noodlestan/conventions-package/art/index.md` — package record rules.
- `./node_modules/@noodlestan/conventions-project-package/art/index.md` — project package rules.
- `./node_modules/@noodlestan/conventions-project-repository/art/index.md` — project repository rules.
- `./node_modules/@noodlestan/conventions-repository/art/index.md` — repository scaffold rules.
- `./node_modules/@noodlestan/conventions-typescript/art/index.md` — TypeScript source rules.
- `./node_modules/@noodlestan/conventions-typescript-testing/art/index.md` — TypeScript testing rules.

In case of ambiguity or conflict applying conventions, follow links from the convention indexes to extended convention files and read the examples there for what to follow and what to avoid.

## Knowledge References

This repository maintains an knowledge reference at `knowledge/index.md` and decision records at `knowledge/records/adr`.

## Workflows

Projects in this repository use the following workflows:

| Workflow / Path                                                            | Purpose                                                                                           |
| -------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| **Planning Work** `$DOMAINS/work/workflows/planning-work/workflow.art`     | Create and manage work item lifecycles, collecting operational instructions according to context. |
| **Delegating Work** `$DOMAINS/work/workflows/delegating-work/workflow.art` | Organize work delegation to sub-agents with validation, execution, and verification.              |
| **Executing Work** `$DOMAINS/work/workflows/executing-work/workflow.art`   | Organize work execution by sub-agents to produce completed, verified outcomes and feedback.       |
| **Deploying** `$DOMAINS/deployments/workflows/deploying/workflow.art`      | Organizes deployment of artefacts in operations.                                                  |

### Planning Work

- The backlog lives at `_backlog/` with subdirectories such as `/3-now` and `/4-next/`.
- The project architecture, principles, and decisions live at `knowledge/`.
- Short-term focus, open questions, and blockers live at `_backlog/_parking-lot.md`.

## Operating Instructions

### Operating Instructions: Setting Up

**Instructions:**

Run from the repository root (monorepo):

```bash
npm ci # to install dependencies.
```

### Operating Instructions: Regenerating the Package Index

**Instructions:**

```bash
npm run generate:package-index
```

On success it rewrites `meta/conventions.json` and `packages/index.md` from the package manifests. See `knowledge/design/scripts.md` for details.

### Operating Instructions: Verifying Completion

**Instructions:**

Runs automatically on pre-commit hook (from the repository root):

```bash
npm run ci:pre-commit # lint, script tests, and package CI (without the package-index check)
npm run peer:check # enforces Noodlestan commons conventions
```

`npm run ci` includes `check:package-index` and fails if the regenerated index differs from what is staged; regenerate and stage it before running the full CI. The package-index check does not run on pre-commit, so intermediate release-sequence commits are not blocked. See `knowledge/design/scripts.md`.
