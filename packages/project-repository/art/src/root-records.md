# Conventions: Project Repository / Root Records

> Extends and overrides `@noodlestan/conventions-repository`.

**Purpose:** Make the project record and its identity discoverable in the project's home repository.

**Description:** Guidance for the project record's location and identity fields.

## Convention: Project Record Location

**Summary:** Place the project record at `_records/project.art` in the repository where the project is hosted, only when the repository root has a roadmap (`_roadmap/`) and/or backlog (`_backlog/`). There is no `Planning` field; planning location is expressed by record placement, `Management`, and `artDependencies`.

**Required when the root has planning:**

```text
_records/project.art
```

## Convention: Project Record Metadata

**Summary:** Record the project's purpose, description, owner when a parent project owns this project, keywords, privacy, and license as applicable. A project does not own itself: omit `Owner` when no parent project applies.

**Required:**

```md
## Project: Art MD

**Purpose:** Express structured data in Markdown.

**Description:** Language specification and libraries for structured Markdown data.

**Keywords:**

- art
- markdown

**Private:** `false`
```

## Convention: Planning Repository artDependencies

**Summary:** Declare the planning repository's implementation relationships in its root manifest's `artDependencies` field, ordered after `publishConfig` per `$OPS/knowledge/design/npm-manifests.md`.

**Required:**

```json
{
  "name": "noodlestan/artificial-planning",
  "private": true,
  "artDependencies": [
    {
      "type": "implementation",
      "repository": "noodlestan/art-md",
      "url": "https://github.com/noodlestan/art-md.git",
      "roles": ["primary"]
    }
  ]
}
```

Use the settled form from `$OPS/knowledge/design/art-dependencies.md`: every entry carries `type` and exactly one of `repository` (a repository slug) or `package` (a canonical npm name), a mandatory `url`, and `roles: ["primary"]` in the settled reciprocal form. At repository level the target is named by its repository slug; `directory` is mandatory on package entries and is carried on a repository entry when the target is a location inside the target repository. Reciprocity is advisory (DECIDED): one-sided declarations can be legitimate and missing reciprocity never blocks.
