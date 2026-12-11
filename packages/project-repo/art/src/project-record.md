# Conventions: Project Repository / Project Record

**Purpose:** Make the project record and its identity discoverable in the project's home repository.

**Description:** These rules own the project record. The repository record, root scaffold, and guide content remain owned by repository and guide conventions; license resource format remains owned by license conventions.

## Convention: Project Record Location

**Summary:** Place the project record at `_records/project.art` in the repository that hosts the project.

**Avoid:**

```text
docs/project.art
```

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

**License:** License: Noodlestan 2026 MIT
```
