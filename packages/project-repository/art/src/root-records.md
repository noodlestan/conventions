# Conventions: Project Repository / Root Records

> Extends and overrides `@noodlestan/conventions-repository`.

**Purpose:** Make the project record and its identity discoverable in the project's home repository.

**Description:** Guidance for the project record's location and identity fields.

## Convention: Project Record Location

**Summary:** Place the project record at `_records/project.art` in the repository that hosts the project.

**Prefer:**

```text
_records/project.art
```

## Convention: Project Record Metadata

**Summary:** Record the project's purpose, description, owner, keywords, privacy, and license as applicable.

**Avoid:**

```md
## Project: Art MD

**Purpose:** Express structured data in Markdown.
```

**Prefer:**

```md
## Project: Art MD

**Purpose:** Express structured data in Markdown.
**Description:** Language specification and libraries for structured Markdown data.
**Owner:** Project: Art MD
**Keywords:**

- art
- markdown

**Private:** `false`
```
