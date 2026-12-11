# Conventions: Project Package / Lifecycle

**Purpose:** Make a project package's publication posture and planning ownership explicit.

**Description:** These rules add project-specific lifecycle and planning metadata without replacing generic manifest or project-repository conventions.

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

**Summary:** State whether package work is planned in the owning project's backlog or in a package-local backlog.

**Avoid:**

```md
**Planning:** backlog
```

**Prefer:**

```md
**Planning Owner:** Project: Art MD
**Backlog:** Project: Art MD
```
