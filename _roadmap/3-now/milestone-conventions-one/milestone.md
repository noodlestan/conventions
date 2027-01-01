# Milestone: Conventions One

**ID:** `conventions-one`

**Status:** `WORKING`

**Template:** `$DOMAINS/milestones/templates/milestone.tart`

**Skill:** `write-milestone`

**Purpose:** Cover Noodlestan's main stacks with single source of truth conventions.

**Description:** Establish convention packages for all core technology stacks used across Noodlestan projects, providing indexed rules with expanded examples for each stack.

## Mandatory Reading

::READ `$DOMAINS/milestones/structures/milestone.art` (Structure) — Defines the milestone structure and nested types.

---

## Path Variables

| Variable       | Resolved Path             | Purpose                         |
| -------------- | ------------------------- | ------------------------------- |
| `$WORKSPACE`   | Current working directory | Workspace root directory        |
| `$MANAGEMENT`  | `checkouts/management/`   | Adoption tracker lives here     |
| `$CONVENTIONS` | `checkouts/conventions/`  | Conventions repository checkout |

## Summary

Cover Noodlestan's main stacks with single source of truth conventions: TypeScript, JSX, SolidJS, SCSS, and future packages for Tests, HTML, Configuration, Markdown, and Art.

---

## Scope

### Consumer Projects

Adoption is tracked by `$MANAGEMENT/_ops/conventions/adoption.md`.

### Convention Packages

The following conventions packages are in progress or planned.

| Package            | Path                                        | Status    |
| ------------------ | ------------------------------------------- | --------- |
| TypeScript         | `$CONVENTIONS/packages/typescript/`         | `ALPHA`   |
| JSX                | `$CONVENTIONS/packages/jsx/`                | `ALPHA`   |
| SCSS               | `$CONVENTIONS/packages/scss/`               | `ALPHA`   |
| SolidJS            | `$CONVENTIONS/packages/solidjs/`            | `DRAFT`   |
| Commits            | `$CONVENTIONS/packages/commits/`            | `DRAFT`   |
| Tests              | `$CONVENTIONS/packages/tests/`              | `PLANNED` |
| TypeScript Testing | `$CONVENTIONS/packages/typescript-testing/` | `PLANNED` |
| Integration Tests  | `$CONVENTIONS/packages/integration-tests/`  | `PLANNED` |
| HTML               | `$CONVENTIONS/packages/html/`               | `PLANNED` |
| Configuration      | `$CONVENTIONS/packages/configuration/`      | `PLANNED` |
| Markdown           | `$CONVENTIONS/packages/markdown/`           | `PLANNED` |
| Art                | `$CONVENTIONS/packages/art/`                | `PLANNED` |

---

## Context

### Upstream Work

| Kind        | Path                                               | Role                                                            |
| ----------- | -------------------------------------------------- | --------------------------------------------------------------- |
| Parking Lot | `$CONVENTIONS/_backlog/_parking-lot.md`            | Tracks short-term actionables, pending questions, and blockers. |
| Source      | `$CONVENTIONS/knowledge/records/adr/taxonomy.art`  | ADR: Package mapping by convention concern.                     |
| Source      | `$CONVENTIONS/knowledge/records/adr/packaging.art` | ADR: Extension chain and package composition.                   |

### Required Skills

- `write-plan` — Writes execution plans and implementation instructions. Required for Planning Work Item.
- `write-milestone` — Writes milestones from roadmaps and backlogs. Required for Planning Work Item.

### Domains

| Domain / Path                                 | Description                                                                        |
| --------------------------------------------- | ---------------------------------------------------------------------------------- |
| Domain: Plans `$DOMAINS/plans/index.md`       | Planning lifecycle for contextualising, drafting, planning, and integrating plans. |
| Domain: Roadmaps `$DOMAINS/roadmaps/index.md` | Roadmaps and milestones coordination.                                              |

### Knowledge

::READ `$CONVENTIONS/knowledge/index.md` (Briefing) — Architecture principles and NFRs. Relevant for Planning Work Item.

---

## Phases

| Index | Name       | Status     |
| ----- | ---------- | ---------- |
| 0     | Baseline   | `DONE`     |
| 1     | Adopt      | `DONE`     |
| 2     | Grow       | `WORKING`  |
| 3     | Distribute | `PLANNING` |

### Phase: 0 — Baseline

**Goal:** Establish foundational convention packages for core stacks.

**Description:** Create indexed convention files with per-group source files containing Avoid/Prefer examples for TypeScript, JSX, SCSS, and SolidJS. Publish initial packages.

**Status:** `DONE`

**Dependencies:**

- None.

### Phase: 1 — Adopt

**Goal:** Use conventions in all noodlestan projects.

**Description:** Add convention packages as dependencies of project repositories udpate `_guide.md` files with "Conventions" sections with reading directives for the installed `$PROJECT/node_modules/@noodlestan/conventions-{name}`. Project by project, integrate learnings, and feed `Phase: 2 - Grow` from each projects's scope. Initialise local `conventions/` directory in repositories/packages that have convention specific to their architecture (Example: No-Comply). Document process of adding conventions to a project.

**Status:** `DONE`

**Dependencies:**

- Phase 0 — Baseline must be complete.

### Phase: 2 — Grow

**Goal:** Expand coverage to additional stacks and mature existing packages.

**Description:** Add convention packages for Tests, HTML, Configuration, Markdown, and Art. Move SolidJS and Commits from DRAFT to ALPHA.

**Status:** -`WORKING`

**Dependencies:**

- Phase 0 — Baseline must be complete.

### Phase: 3 — Refine Distribution

**Goal:** Author conventions in pure art format (resources) and generate index on compile time.

**Description:** Abstract conventions to art files, generate index compile before distribution. Create skills to `adopt-conventions` (install and configure), `audit-convention-adoption` and `write-convention-draft`.

**Status:** -`PLANNING`

**Dependencies:**

- `@art-js/fs-records` needs to be functional.
- Phase 0 — Baseline must be complete.

---

## Items

| Phase | Resource / Record                                                                                          | Status  |
| ----- | ---------------------------------------------------------------------------------------------------------- | ------- |
| 0     | Plan: Noodlestan Refs Package `_backlog/1-done/plan-noodlestan-refs-package/plan.md`                       | `DONE`  |
| 0     | Plan: Prepare Conventions for Distribution `_backlog/1-done/plan-prepare-for-distribution/plan.md`         | `DONE`  |
| 0     | Plan: Indexes and Grouped Details `_backlog/1-done/plan-indexes-and-grouped-details/plan.md`               | `DONE`  |
| 1     | Plan: Integrate Conventions in Workflows `_backlog/1-done/plan-integrate-conventions-in-workflows/plan.md` | `DONE`  |
| 1     | Plan: Pilot Project Adoption (Art MD) `_backlog/1-done/plan-pilot-project-adoption-art-md/plan.md`         | `DONE`  |
| 2     | Plan: Create Conventions: Unit Tests `_backlog/1-done/plan-create-conventions-unit-tests/plan.md`          | `DONE`  |
| 2     | Plan: Amend TypeScript Conventions `_backlog/1-done/plan-amend-typescript-conventions/plan.md`             | `DONE`  |
| 2     | Plan: No-Interface Convention `_backlog/4-next/plan-no-interface-convention/plan.md`                       | `READY` |
| 3     | Plan: Publish Conventions Index `_backlog/1-done/plan-publish-conventions-index/plan.md`                   | `DONE`  |
| 3     | Plan: Add Write Conventions Skill `_backlog/4-now/plan-add-write-conventions-skill/plan.md`                | `READY` |
| 3     | Plan: Add Manage Conventions Skill `_backlog/3-now/plan-add-manage-conventions-skill/plan.md`              | `READY` |
| 3     | Plan: Publish Commits Convention `_backlog/4-next/plan-publish-commits-convention/plan.md`                 | `READY` |

---

## Work

### Next

- Plan: Add Write Conventions Skill
- Plan: Add Manage Conventions Skill
- Plan: Publish Commits Convention
- Add more convention packages.

### Blockers

- `@art-js/fs-records` needs to be functional.

---

## Coordination

### Not In Scope

- None.

### Evidence

- Convention packages published to npm at 0.0.1.

### Findings

- None.

### Decisions

- **Group naming:** Groups use `Conventions: {Package} / {Group}` in source files and `### {Group}` in index files.
- **Rule format:** Index uses `- **{Terse Name}** – {Summary}` (max ~200 chars, code snippet when useful).
- **Source format:** Each convention has `## Convention: {Name}`, `**Summary:**`, `**Avoid:**`, `**Prefer:**` (or `**Forbidden:**` for absolute bans).

### Knowledge to Update

- None.

### Follow Ups

- Create `@noodlestan/conventions-standard-ui` package or integrate theming into existing packages.
- Expand SolidJS conventions beyond the current 4 rules.
- Add cross-reference validation script.

### Feedback

- None.
