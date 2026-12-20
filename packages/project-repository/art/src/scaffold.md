# Conventions: Project Repository / Scaffold

> Extends and overrides `@noodlestan/conventions-repository`.

**Purpose:** Add the project record to the repository root scaffold.

**Description:** Guidance for the one additional root record and for the project-repository templates.

## Convention: Project Record in Root Scaffold

**Summary:** Add `_records/project.art` to the repository scaffold required by the repository conventions only when the repository root has a roadmap (`_roadmap/`) and/or backlog (`_backlog/`).

**Prefer:**

```text
_repository scaffold from conventions-repository_
+ _records/project.art
```

## Convention: Project Repository Templates

**Summary:** Start project-repository guides and READMEs from this package's templates, replacing placeholders with project and repository record values.

**Prefer:**

```text
README.md  — templates/README.md, filled from _records/project.art
_guide.md  — templates/_guide.md, filled from the project and repository records
```
