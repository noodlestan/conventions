# Conventions: Project Repository / Guide

> Extends and overrides `@noodlestan/conventions-repository`.

**Purpose:** Make the project and repository records visible together in the root guide.

**Description:** Guidance for the guide's Records Management entries in a project-hosting repository.

## Convention: Root Record Integration

**Summary:** Name the repository record always, and the project record when the root has a roadmap (`_roadmap/`) and/or backlog (`_backlog/`), in the root guide's Records Management section.

**Avoid:**

```md
## Records Management

- **Repository:** `_records/repository.art`
```

**Prefer:**

```md
## Records Management

- **Project:** `_records/project.art`
- **Repository:** `_records/repository.art`
```
