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

## Convention: Behavior Boundary

**Summary:** Leave application and library behavior rules to their owning packages; keep only project context here.

**Prefer:**

```text
Apply project-package + library conventions.
```
