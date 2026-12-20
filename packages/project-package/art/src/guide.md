# Conventions: Project Package / Guide

> Extends and overrides `@noodlestan/conventions-package`.

**Purpose:** Make the owning project visible from the package guide.

**Description:** Guidance for the guide's Records Management entries in a project-owned package.

## Convention: Project Owner in Guide

**Summary:** Name the owning project in the package guide's Records Management section.

**Avoid:**

```md
## Records Management

- **Package:** `_records/package.art`
```

**Prefer:**

```md
## Records Management

- **Owner:** Project: Art MD
- **Package:** `_records/package.art`
```

## Convention: Planning Package Project in Guide

**Summary:** Where a package has its own roadmap and/or backlog, name its project record in the package guide's Records Management section.

**Prefer:**

```md
## Records Management

- **Project:** `_records/project.art`
```
