# Plan: No-Interface Convention (TypeScript)

**ID:** `no-interface-convention`

**Status:** `READY`

**Template:** `$DOMAINS/plans/templates/plan.tart`

**Has Context File:** `FALSE`

**Skill:** `write-plan`

**Purpose:** Rework Convention: No Interface so `type` stays the default while `interface` is explicitly allowed where declaration-merging semantics are required, fix the contradictory `interface` examples under Convention: Boolean Naming, and release `@noodlestan/conventions-typescript@0.3.0`.

**Description:** Conventions-local plan split from the combined Art MD + Conventions plan at `$ART_MD_PLAN` (option B: conventions work lives in the conventions repo tracked by Milestone: Conventions One; the Art MD plan slims to art-md-only and depends on the published `0.3.0`). The validation found the two `interface` examples under Convention: Boolean Naming contradict Convention: No Interface and that the constructs package's open maps legitimately need declaration merging. This plan reworks the rule, updates the index summary, bumps `0.2.0` → `0.3.0`, commits release, generated metadata, and lockfile separately, and stops at the publish pause for the user to run `npm publish`. Downstream Art MD work (`bump-art-md-conventions-pin`, primitives conversion, primitives release) lives in `$ART_MD_PLAN`.

## Mandatory Reading

::READ `$DOMAINS/plans/structures/plan.art` (Structure) — Describe the work-item changes through a series of iterations and commits with detailed instructions.

---

## Path Variables

This section lists the path variables used throughout the Plan file and its downstream work items. All file references in the Plan and downstream work items MUST use these variables — never bare filesystem paths.

| Variable          | Resolved Path                                                                           | Purpose                                                           |
| ----------------- | --------------------------------------------------------------------------------------- | ----------------------------------------------------------------- |
| `$WORKSPACE`      | Current working directory                                                               | Workspace root directory.                                         |
| `$CONVENTIONS`    | `$WORKSPACE/checkouts/conventions`                                                      | Conventions monorepo checkout.                                    |
| `$CONVENTIONS_TS` | `$CONVENTIONS/packages/typescript`                                                      | `@noodlestan/conventions-typescript` package to edit and release. |
| `$PLAN`           | `$CONVENTIONS/_backlog/4-next/plan-no-interface-convention`                             | This plan and its instructions.                                   |
| `$DOMAINS`        | `$WORKSPACE/.agents/domains`                                                            | Agent domains (plans, work, commits, operations, ...).            |
| `$ART_MD`         | `$WORKSPACE/checkouts/art-md`                                                           | Downstream consumer checkout (not changed by this plan).          |
| `$ART_MD_PLAN`    | `$WORKSPACE/checkouts/artificials/plan/md/_backlog/4-next/plan-no-interface-convention` | Downstream Art MD plan consuming the published `0.3.0`.           |

## Summary

Rework Convention: No Interface so `type` stays the default while `interface` is explicitly allowed where declaration merging is required; fix the `interface` examples under Convention: Boolean Naming so no convention contradicts the rule; update the TypeScript conventions index summary; and release `@noodlestan/conventions-typescript@0.3.0` as three separate commits (release, generated metadata, lockfile) followed by a user publish pause. Downstream Art MD pin bump and conversion remain in `$ART_MD_PLAN`.

## Context

### Upstream Work

| Kind       | Path                                                                    | Role                                                                                                                                              |
| ---------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| Plan       | `$ART_MD_PLAN/plan.md`                                                  | Combined Art MD + Conventions plan this scope was split from; retains the Art MD iterations and the downstream dependency on this plan's publish. |
| Milestone  | `$CONVENTIONS/_roadmap/3-now/milestone-conventions-one/milestone.md`    | Tracks this plan as an item under Phase 2 — Grow.                                                                                                 |
| Convention | `$CONVENTIONS_TS/art/src/types.md` — Convention: No Interface           | The rule to rework.                                                                                                                               |
| Convention | `$CONVENTIONS_TS/art/src/explicit-code.md` — Convention: Boolean Naming | Contains `interface` examples in Avoid and Prefer positions.                                                                                      |
| Convention | `$CONVENTIONS_TS/art/index.md`                                          | Index summary for No Interface.                                                                                                                   |

### Required Skills

- `write-plan` — Writes execution plans and implementation instructions. Required for Planning Work Item.
- `render-template` — Renders plan and instruction artefacts. Required for Drafting, Refining.

### Domains

| Domain / Path                                 | Description                                                                  |
| --------------------------------------------- | ---------------------------------------------------------------------------- |
| Domain: Plans `$DOMAINS/plans/index.md`       | Planning lifecycle for contextualising, drafting, planning, and integrating. |
| Domain: Commits `$DOMAINS/commits/index.md`   | Commit blueprints, policies, and statuses.                                   |
| Domain: Packages `$DOMAINS/packages/index.md` | Represents publishable libraries and CLIs, their grouping and publications.  |

### Knowledge

::READ `$WORKSPACE/_guide.md` (Guide) — Defines workspace operations, commit conventions, and verification. Relevant for Setting Up, Writing Commit Message, Verifying Completion.
::READ `$CONVENTIONS/_guide.md` (Guide) — Defines conventions repository setup, layout, and verification. Relevant for Setting Up, Verifying Step, Verifying Completion.
::READ `$CONVENTIONS_TS/_guide.md` (Guide) — Defines conventions package setup, layout, and verification. Relevant for Setting Up, Verifying Step, Verifying Completion.
::READ `$WORKSPACE/knowledge/conventions/writing-commit-message.art` (Conventions) — Allowed commit types, scopes, and message format. Relevant for Writing Commit Message.
::READ `$CONVENTIONS_TS/art/src/types.md` (Convention) — Convention: No Interface, to be reworked.
::READ `$CONVENTIONS_TS/art/src/explicit-code.md` (Convention) — Convention: Boolean Naming, whose examples use `interface`.
::READ `$CONVENTIONS_TS/art/index.md` (Convention Index) — No Interface summary to keep in sync.
::READ `$CONVENTIONS_TS/package.json` (Manifest) — Package version `0.2.0`, files, and lint-only `ci`.
::READ `$CONVENTIONS_TS/CHANGELOG.md` (Changelog) — Current `0.2.0` entry and format.
::READ `$CONVENTIONS/package.json` (Manifest) — Root `ci` runs `check:package-index`; generated metadata depends on package versions.
::READ `$CONVENTIONS/scripts/check-package-index/index.ts` (Script) — Proves `meta/conventions.json` and `packages/index.md` must be in sync with package versions.

## Scope

Reworks the TypeScript conventions source, keeps its index and changelog consistent, and prepares the `0.3.0` release inside `$CONVENTIONS`. Art MD conversion and release are out of scope and handled in `$ART_MD_PLAN` after this package is published.

### (Scope) Package: TypeScript Conventions

**Record:** `$CONVENTIONS_TS/_records/package.art`

**Role:** — Changes required.

**Partial:**

- `path` — `$CONVENTIONS_TS/`
- `canonicalName` — `@noodlestan/conventions-typescript`
- `version` — `0.2.0` published; bumped to `0.3.0` in this plan
- `deployment` — NPM Package Deployment: TypeScript Conventions

**Changes:**

— Rework `$CONVENTIONS_TS/art/src/types.md` Convention: No Interface: prefer `type`; allow `interface` only where declaration-merging semantics are required.

— Fix `$CONVENTIONS_TS/art/src/explicit-code.md` Convention: Boolean Naming: replace both `interface {` examples with named `type` object literals.

— Update `$CONVENTIONS_TS/art/index.md` summary line for No Interface.

— Bump `$CONVENTIONS_TS/package.json` `0.2.0` → `0.3.0`, add CHANGELOG `0.3.0`, sync generated metadata (`$CONVENTIONS/meta/conventions.json`, `$CONVENTIONS/packages/index.md`) and `$CONVENTIONS/package-lock.json`, commit release/package-lock separately, and pause for user `npm publish`.

**Operations:**

— Publish `@noodlestan/conventions-typescript@0.3.0` (user runs `npm publish` at the publish pause).

**Dependencies:**

- None.

### Out of Scope

- **Art MD pin bump, primitive conversions, and primitives release** — owned by `$ART_MD_PLAN`; its iteration `bump-art-md-conventions-pin` depends on this plan's published `@noodlestan/conventions-typescript@0.3.0`.
- **Other workspace consumers of `@noodlestan/conventions-typescript@0.2.0`** — `$CONVENTIONS/package.json`, `$CONVENTIONS/packages/jsx/package.json`, `$CONVENTIONS/packages/typescript-testing/package.json`, and other checkouts (art-md, art-works, no-comply, purrception, noodlestan-web, commons, art-boards, art-rooms, workspace-tooling) remain pinned to `0.2.0`; recorded as follow-up.
- **Fixing `_records/package.art` Version drift** — `$CONVENTIONS_TS/_records/package.art` says `0.1.1`; not touched by the locked release-commit scope; recorded as follow-up.
- **Publishing npm packages** — the user runs `npm publish` at the publish pause. Execution agents never publish.

## Execution Context

Execution occurs from `$WORKSPACE/`. All work is performed in `$CONVENTIONS` on branch `main`. Current validated state (2027-01-01): `@noodlestan/conventions-typescript@0.2.0`; `@noodlestan/conventions-jsx@0.2.0`; `@noodlestan/conventions-typescript-testing@0.2.1`; root `$CONVENTIONS/package.json` devDependencies pin `@noodlestan/conventions-typescript@0.2.0`. The conventions repository's pre-commit hook (`$CONVENTIONS/lefthook.yml`) runs `npm run peer:check` and `npm run ci:pre-commit` (`npm run lint && npm run test:scripts && turbo run ci`); full `npm run ci` runs `ci:root` (`npm run lint && npm run test:scripts && npm run check:package-index`) and `turbo run ci`. `check:package-index` runs `generate:package-index` then fails if `$CONVENTIONS/meta/conventions.json` or `$CONVENTIONS/packages/index.md` have unstaged changes, so it is intentionally excluded from pre-commit and enforced by full `npm run ci` on the final tree. Therefore a version bump still requires a generated-metadata commit separate from the locked two-file release commit, and a separate `package-lock.json` commit; all commits run with hooks enabled.

---

## Items:

| Iteration / Instructions                                                                     | Status  |
| -------------------------------------------------------------------------------------------- | ------- |
| Iteration: Rework TypeScript Conventions `./instructions/rework-typescript-conventions.md`   | `READY` |
| Iteration: Release TypeScript Conventions `./instructions/release-typescript-conventions.md` | `READY` |

### Iteration: Rework TypeScript Conventions

**Id:** `rework-typescript-conventions`

**Status:** `READY`

**Purpose:** Eliminate the contradiction between No Interface and the Boolean Naming examples, and make No Interface explicitly allow declaration-merging interfaces so open registries such as the Art MD constructs maps are compliant.

**Description:** Edit `$CONVENTIONS_TS/art/src/types.md`, `$CONVENTIONS_TS/art/src/explicit-code.md`, and `$CONVENTIONS_TS/art/index.md` with the exact text in this plan and the instruction file. No version bump, CHANGELOG, or generated-metadata changes in this iteration.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/rework-typescript-conventions.md`

**Changes:**

- Replace the Convention: No Interface section in `$CONVENTIONS_TS/art/src/types.md` with the expanded prefer-`type`, allow-declaration-merging rule.
- Replace both anonymous `interface {` examples in `$CONVENTIONS_TS/art/src/explicit-code.md` Convention: Boolean Naming with named `type` object literals.
- Update the No Interface summary in `$CONVENTIONS_TS/art/index.md` to match the new summary.
- Validate with `$CONVENTIONS_TS` `npm run lint` and `$CONVENTIONS` `npm run ci` and `npm run peer:check`.

**Dependencies:**

- None.

#### Commits:

| ID                              | Repository / Checkout / Branch        | Policy   | Hash  | Status     |
| ------------------------------- | ------------------------------------- | -------- | ----- | ---------- |
| `rework-typescript-conventions` | Conventions / `$CONVENTIONS` / `main` | `NOPUSH` | (TBD) | `AUTHORED` |

##### Commit: `rework-typescript-conventions`

**Repository:** Conventions

**Message:**

```text
build(typescript): Allow interfaces where declaration merging is required.

- Prefer type declarations; permit interface for declaration merging.
- Replace interface examples in Boolean Naming with type literals.
```

### Iteration: Release TypeScript Conventions

**Id:** `release-typescript-conventions`

**Status:** `READY`

**Purpose:** Publish the reworked convention as `@noodlestan/conventions-typescript@0.3.0`, preserving the release-commit/lockfile split and pausing for the user to publish before any consumer pin is changed.

**Description:** Bump `$CONVENTIONS_TS/package.json` `0.2.0` → `0.3.0`, add the `0.3.0` CHANGELOG entry, regenerate `$CONVENTIONS/meta/conventions.json` and `$CONVENTIONS/packages/index.md`, create the release commit with only `package.json` + `CHANGELOG.md`, then commit generated metadata and `package-lock.json` separately, and stop for the user's `npm publish`. All commits run with hooks enabled: the root-cause pre-commit fix (see Decisions) keeps `check:package-index` in full `npm run ci` without blocking the intermediate release-sequence commits.

**Instructions Mode:** `INSTRUCTIONS_SELF_CONTAINED_FILE`

**Instructions:** `./instructions/release-typescript-conventions.md`

**Changes:**

- `$CONVENTIONS_TS/package.json`: version `0.2.0` → `0.3.0`.
- `$CONVENTIONS_TS/CHANGELOG.md`: prepend `## 0.3.0` entry.
- `$CONVENTIONS/meta/conventions.json` and `$CONVENTIONS/packages/index.md`: regenerated package metadata (Version `0.3.0`, Published remains `0.2.0` until publish).
- `$CONVENTIONS/package-lock.json`: synced by `npm install`.
- Commits: `release(typescript): 0.3.0.` (only `package.json` + `CHANGELOG.md`, hooks enabled), generated-metadata commit, and `package-lock.json` commit.
- Publish pause for user: `cd $CONVENTIONS_TS && npm publish`.

**Dependencies:**

- Iteration `rework-typescript-conventions`.

#### Commits:

| ID                                 | Repository / Checkout / Branch        | Policy   | Hash  | Status     |
| ---------------------------------- | ------------------------------------- | -------- | ----- | ---------- |
| `release-typescript`               | Conventions / `$CONVENTIONS` / `main` | `NOPUSH` | (TBD) | `AUTHORED` |
| `sync-conventions-meta-typescript` | Conventions / `$CONVENTIONS` / `main` | `NOPUSH` | (TBD) | `AUTHORED` |
| `update-lockfile-typescript`       | Conventions / `$CONVENTIONS` / `main` | `NOPUSH` | (TBD) | `AUTHORED` |

##### Commit: `release-typescript`

**Repository:** Conventions

**Message:**

```text
release(typescript): 0.3.0.

- Allow interface where declaration merging is required; align Boolean Naming examples.
```

##### Commit: `sync-conventions-meta-typescript`

**Repository:** Conventions

**Message:**

```text
configs(conventions): Sync generated package metadata for typescript 0.3.0.
```

##### Commit: `update-lockfile-typescript`

**Repository:** Conventions

**Message:**

```text
chore(conventions): Update package-lock.json for typescript 0.3.0.
```

## Work

### Next

The root-cause pre-commit fix is recorded under Decisions and executed as commit `tooling(conventions): ...` before the iterations. Delegate Iteration `rework-typescript-conventions`, then Iteration `release-typescript-conventions` with hooks enabled; stop at the publish pause until the user publishes `@noodlestan/conventions-typescript@0.3.0`. The downstream Art MD plan (`$ART_MD_PLAN`) then resumes at its iteration `bump-art-md-conventions-pin`.

### Blockers

- **`@noodlestan/conventions-typescript@0.3.0`** must be published by the user at the publish pause before `$ART_MD_PLAN` iteration `bump-art-md-conventions-pin` can resolve the new pin.

---

## Operating Instructions

### Writing Commit Message

**Purpose:** Write standardized commit messages according to context conventions.

**Instructions:** (From `$WORKSPACE/_guide.md`)

1. Read commit message conventions from `$WORKSPACE/knowledge/conventions/writing-commit-message.art`.
2. Write the commit message following the rules defined there.
3. Bullet points in commit messages must be one consecutive block; blank lines between bullets are FORBIDDEN.

### Setting Up

**Purpose:** Prepare the execution environment.

**Instructions:** (From `$WORKSPACE/_guide.md`)

Run from `$WORKSPACE`:

```bash
npm ci # to install workspace dependencies.
```

**Instructions:** (From `$CONVENTIONS/_guide.md`)

Run from `$CONVENTIONS/`:

```bash
npm ci # to install conventions dependencies.
```

### Verifying Step

**Purpose:** Confirm a step is correct before continuing.

**Instructions:** (From `$CONVENTIONS_TS/_guide.md`)

From `$CONVENTIONS_TS/`:

```bash
npm run lint # prettier check on the conventions package
```

**Instructions:** (From `$CONVENTIONS/_guide.md`)

From `$CONVENTIONS/`:

```bash
npm run ci # lint, scripts tests, check:package-index, and turbo ci
npm run peer:check # enforces Noodlestan commons conventions
```

### Verifying Completion

**Purpose:** Confirm the work item is complete and satisfies its intended outcome.

**Instructions:** (From `$CONVENTIONS_TS/_guide.md` and `$CONVENTIONS/_guide.md`)

From `$CONVENTIONS_TS/`:

```bash
npm run lint
```

From `$CONVENTIONS/`:

```bash
npm run ci
npm run peer:check
```

---

## Coordination

### Not In Scope

- **Art MD pin bump, primitive conversions, and primitives release** — owned by `$ART_MD_PLAN`; its iteration `bump-art-md-conventions-pin` depends on this plan's published `0.3.0`.
- **Other consumers of `@noodlestan/conventions-typescript@0.2.0`** — remain on `0.2.0` and require separate bumps.
- **Publishing npm packages** — the user publishes at the publish pause; workers stop before `npm publish`.

### Evidence

- **Conventions audit (all files in `$CONVENTIONS_TS/art/src/*.md`)**: `control-flow.md` — no `interface`; `filesystem.md` — no `interface`; `flat-code.md` — no `interface`; `literals.md` — no `interface`; `strict-code.md` — no `interface`; `types.md:14` — `interface User` under **Avoid** (intentional illustration; reworked convention keeps it under Avoid); `explicit-code.md:135` — anonymous `interface {` under **Avoid** of Convention: Boolean Naming; `explicit-code.md:145` — anonymous `interface {` under **Prefer** of Convention: Boolean Naming. The two `explicit-code.md` examples contradict No Interface (and are syntactically anonymous interfaces); both are replaced with named `type` literals. `art/index.md:38` repeats the old summary and is updated.

- **Proposed exact Convention: No Interface text** (to be written to `$CONVENTIONS_TS/art/src/types.md`):

  ````md
  ## Convention: No Interface

  **Summary:** Prefer `type` declarations; use `interface` only where its declaration-merging semantics are required.

  **Avoid:**

  ```ts
  interface User {
    name: string;
    email: string;
  }
  ```

  **Prefer:**

  ```ts
  type User = {
    name: string;
    email: string;
  };
  ```

  **Allowed:**

  ```ts
  // Open registry: other modules or packages may augment this interface.
  export interface BlockConstructMap {
    SectionBlock: SectionBlock;
  }
  ```

  Use `interface` only when the type must remain open to declaration merging, including module or global augmentation. Name the merge site in a comment and keep any repository convention-ignore annotation where the project requires one.
  ````

- **Proposed exact Boolean Naming replacements** (`$CONVENTIONS_TS/art/src/explicit-code.md`): **Avoid** block becomes `const isActive = true;` followed by `type Toggle = { readonly isVisible: boolean; active: () => boolean; };`; **Prefer** block becomes `const active = true;` followed by `type Toggle = { readonly visible: boolean; isActive: () => boolean; };`. **Proposed index summary** (`$CONVENTIONS_TS/art/index.md:38`): `- **No Interface** – Prefer \`type\` declarations; use \`interface\` only where its declaration-merging semantics are required.`

- **Conventions release mechanics**: `$CONVENTIONS_TS/package.json` is `@noodlestan/conventions-typescript` `0.2.0`, `private: false`, `files: ["art","README.md","LICENSE-MIT","CHANGELOG.md"]`, `scripts.ci = npm run lint` (lint only; no build/test). Root `$CONVENTIONS/package.json` has `ci:root = npm run lint && npm run test:scripts && npm run check:package-index`, `ci:pre-commit = npm run lint && npm run test:scripts && turbo run ci`, and `ci = npm run ci:root && turbo run ci`; `lefthook.yml` runs `peer:check` then `ci:pre-commit` pre-commit. `check:package-index` runs `generate:package-index` and fails if `$CONVENTIONS/meta/conventions.json` or `$CONVENTIONS/packages/index.md` is dirty/unstaged (`$CONVENTIONS/scripts/check-package-index/index.ts`). Both are generated from each package's `package.json` version (and `npm info` for published version), so the `0.2.0` → `0.3.0` bump requires committing these two generated files in addition to the locked `package.json` + `CHANGELOG.md` release commit and the separate lockfile commit. `$CONVENTIONS_TS/_records/package.art` currently records `Version: 0.1.1` (pre-existing drift; not edited here). Because `$CONVENTIONS/packages/jsx/package.json:37` (package `0.2.0`) and `$CONVENTIONS/packages/typescript-testing/package.json:36` (package `0.2.1`) stay pinned to `@noodlestan/conventions-typescript@0.2.0`, `npm install` after the `0.3.0` bump also adds lockfile entries for nested registry copies of `@noodlestan/conventions-typescript@0.2.0` under those workspaces; this is expected and is not a pin change to those packages.

- **Downstream dependency**: `$ART_MD_PLAN` retains the Art MD iterations (`bump-art-md-conventions-pin`, `convert-primitives-interfaces`, `convert-codec-test-interfaces`, `release-primitives-package`). Its `bump-art-md-conventions-pin` iteration requires this plan's `release-typescript-conventions` to be executed and `@noodlestan/conventions-typescript@0.3.0` to be published by the user.

### Findings

- **Two convention examples are contradictory.** `explicit-code.md` line 145 uses `interface` inside a **Prefer** block; line 135 uses the same invalid anonymous `interface` inside **Avoid**. Replacing both with named `type` literals removes the contradiction without weakening the boolean-naming lesson.
- **A conventions release creates generated metadata churn beyond `package.json` + `CHANGELOG.md`.** Because `check:package-index` is part of `ci`, `$CONVENTIONS/meta/conventions.json` and `$CONVENTIONS/packages/index.md` must be regenerated and committed after the version bump. The lockfile is also separate.
- **The pre-commit hook previously blocked the two-file release commit.** Since `check:package-index` regenerates metadata from the bumped `package.json` and fails while the regenerated files are unstaged, running it in pre-commit blocked a release commit limited to `package.json` + `CHANGELOG.md`. The root-cause fix keeps the check in full `npm run ci` but excludes it from the pre-commit hook.
- **Package record version is stale.** `$CONVENTIONS_TS/_records/package.art` states `0.1.1` while `package.json` and npm are at `0.2.0`; out of scope, recorded as follow-up.

### Decisions

- **Keep the convention title `No Interface`** while broadening it to "prefer `type`; allow `interface` for declaration merging". Keeping the title preserves the existing `@conventions-ignore Conventions: Typescript / Types / No Interface` reference and all documentation links; the summary carries the nuanced rule.
- **Allow `interface` only for declaration-merging semantics**, including module and global augmentation. This covers open registries such as `@art-md/constructs`'s maps and any future open registry; plain object shapes must remain `type` aliases.
- **Version bump `0.2.0` → `0.3.0`** for `@noodlestan/conventions-typescript`: this changes a normative convention (new allowed case), a feature-level change rather than a typo/patch; the package's history uses minor bumps for rule amendments and patch bumps for fixes. CHANGELOG entry:

  ```md
  ## 0.3.0

  ### Changed

  - **Types / No Interface** – Prefer `type` declarations and allow `interface` only where declaration merging is required.
  - **Explicit Code / Boolean Naming** – Replace `interface` examples with `type` declarations to match No Interface.
  ```

- **Release commit contains only `$CONVENTIONS_TS/package.json` + `$CONVENTIONS_TS/CHANGELOG.md`**. Generated metadata (`$CONVENTIONS/meta/conventions.json`, `$CONVENTIONS/packages/index.md`) is committed separately next, then `$CONVENTIONS/package-lock.json`. This preserves the locked release-commit/lockfile split and satisfies full `npm run ci` once the generated metadata commit lands.
- **Pre-commit root-cause fix: exclude `check:package-index` from pre-commit, keep it in full `npm run ci`.** The principle is that the check checks the final tree without blocking intermediate release-sequence commits. Implemented by adding `ci:pre-commit` (`npm run lint && npm run test:scripts && turbo run ci`) in `$CONVENTIONS/package.json` and pointing `$CONVENTIONS/lefthook.yml` pre-commit `ci` at it; `npm run ci` still runs `ci:root` including `check:package-index`. Updated `$CONVENTIONS/_guide.md`, `$CONVENTIONS/knowledge/design/scripts.md`, and `$CONVENTIONS/knowledge/overview.md`. Committed as `tooling(conventions): Run package-index check only in full CI.` Candidate evaluation: (a) pre-commit ci subset excluding `check:package-index` — chosen, minimal, no bypass flags, full CI still fails on stale metadata; (b) lefthook `continue_on_error`/report-only — rejected because lefthook 2.2.2's schema and binary do not support `continue_on_error` for commands (no such key exists), and an emulated `|| true` would also suppress real failures; (c) include generated metadata in the release commit — rejected because it breaks the required release-commit package.json + CHANGELOG.md split.
- **Publish pause for the user** at the end of `release-typescript-conventions`: the worker stops before `npm publish`; the user runs `cd $CONVENTIONS_TS && npm publish` and confirms `0.3.0` is published.
- **Downstream dependency is the Art MD plan's pin-bump iteration**, not an iteration here: `$ART_MD_PLAN` iteration `bump-art-md-conventions-pin` consumes the published `@noodlestan/conventions-typescript@0.3.0`.

### Open Questions

- None.

### Knowledge to Update

- `$CONVENTIONS_TS/art/src/types.md` — reworked Convention: No Interface.
- `$CONVENTIONS_TS/art/src/explicit-code.md` — Boolean Naming examples use `type`.
- `$CONVENTIONS_TS/art/index.md` — updated summary.
- `$CONVENTIONS_TS/CHANGELOG.md` — `0.3.0` entry.
- `$CONVENTIONS_TS/package.json` — version `0.3.0`.
- `$CONVENTIONS/meta/conventions.json` and `$CONVENTIONS/packages/index.md` — regenerated package metadata.
- `$CONVENTIONS/package-lock.json` — synced lockfile.

### Follow Ups

- **Other `@noodlestan/conventions-typescript` consumers** — `$CONVENTIONS/package.json`, `$CONVENTIONS/packages/jsx/package.json`, `$CONVENTIONS/packages/typescript-testing/package.json`, and other checkouts (art-md is handled in `$ART_MD_PLAN`; art-works, no-comply, purrception, noodlestan-web, commons, art-boards, art-rooms, workspace-tooling) remain pinned to `0.2.0`; audit and bump them separately.
- **`@noodlestan/conventions-typescript` package record** — `$CONVENTIONS_TS/_records/package.art` reports `Version: 0.1.1`; sync if repository policy requires.
- **Confirm published `0.3.0` in metadata** — after the user publishes, rerun `npm run generate:package-index` (or the next plan's verification) so the Published column reflects `0.3.0`.

### Feedback

- None.
