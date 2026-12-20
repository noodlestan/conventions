# Conventions: Project Package / Project Context

> Extends and overrides `@noodlestan/conventions-package`.

**Purpose:** Make the owning project and the package's place within it explicit in the package record.

**Description:** Guidance for ownership, path, publication state, and planning metadata added to the package record.

## Convention: Project Owner

**Summary:** Identify the owning project in the package record with an explicit `Owner: Project: {name}` field.

**Avoid:**

```md
**Owner:** Noodlestan Collective
```

**Prefer:**

```md
**Owner:** Project: Art MD
```

## Convention: Project Path

**Summary:** Record the package path relative to the owning project in the package record's `Path` field.

**Avoid:**

```md
**Path:** `package/`
```

**Prefer:**

```md
**Path:** `libs/parser/`
```

## Convention: Lifecycle Metadata

**Summary:** Record whether the project package is published and private in the package record.

**Avoid:**

```md
**Published:** true
```

**Prefer:**

```md
**Published:** `false`
**Private:** `true`
```

## Convention: Planning Ownership

**Summary:** State whether package work is planned in the project backlog or a package-local backlog.

**Prefer:**

```md
**Planning Owner:** Project: Art MD
**Backlog:** Project: Art MD
```

## Convention: Planning-Side Project Record

**Summary:** Where a package has its own roadmap (`_roadmap/`) and/or backlog (`_backlog/`), carry its project record at `_records/project.art`. The `Repository` field names the planning repository where the project is hosted; there is no `Planning` field, and `Owner` names a parent project only when one applies (a project does not own itself).

**Required when the package has its own planning:**

```md
## Project: Metro One

**Owner:** Project: Stickfoo Project

**Repository:** Repository: Stickfoo Project

**Resources:**

- Package: Metro One
```

## Convention: Behavior Boundary

**Summary:** Leave application and library behavior rules to their owning packages; keep only project context here.

**Prefer:**

```text
Apply project-package + library conventions.
```

## Convention: Reciprocal artDependencies Declarations

**Summary:** Declare the package's planning relationship in its `artDependencies` field, ordered after `publishConfig` per `$OPS/knowledge/design/npm-manifests.md`, and keep the reciprocal planning-side declaration consistent with it.

**Required:**

```json
{
  "name": "@stickfoo/metro-one",
  "private": true,
  "artDependencies": [
    {
      "type": "planning",
      "repository": "noodlestan/stickfoo-project",
      "url": "https://github.com/noodlestan/stickfoo-project.git",
      "directory": "metro/apps/one",
      "roles": ["primary"]
    }
  ]
}
```

Use the settled form from `$OPS/knowledge/design/art-dependencies.md`: every entry carries `type` and exactly one of `repository` (a repository slug) or `package` (a canonical npm name), a mandatory `url`, and `roles: ["primary"]` in the settled reciprocal form. Keep the two sides consistent, not identical: the planning counterpart declares this package with `type: "implementation"`, `package: "@stickfoo/metro-one"`, `directory: "apps/one"`, and `roles: ["primary"]`. Each `directory` names the target's path inside the target repository, so the values differ between the sides and must not be copied across; the settled reciprocal form carries `roles: ["primary"]` on both sides. Reciprocity is advisory (DECIDED): tools warn on one-sided pairs and never block, and one-sided declarations can be legitimate.
