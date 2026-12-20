# Conventions: Repository / Root Records

**Purpose:** Make the repository boundary discoverable from its root record.

**Description:** Guidance for the root repository record and its identity metadata. Project-record content remains owned by the project-repository conventions.

## Convention: Root Repository Record

**Summary:** Place the repository record at `_records/repository.art` at the repository root.

**Required:**

```text
_records/repository.art
```

## Convention: Repository Record Metadata

**Summary:** Record applicable repository identity, ownership, workspace, toolchain, package-file, and `Dependency Set` metadata.

**Required:**

```md
## Repository: Example

**Purpose:** Host the repository.

**Owner:** Project: Example

**Canonical:** `example/example`

**Workspaces:** None

**PackageFile:** package.json

**Dependency Set:**

- Dependency Set: Root Tools
- Dependency Set: Root Lint
```

Name one set per list entry, following `$OPS/knowledge/design/dependency-sets.md` §1; a comma-joined entry names no single set and cannot resolve.

## Convention: Root Manifest artDependencies

**Summary:** Declare repository-level planning, implementation, or support relationships in the root manifest's `artDependencies` field, ordered after `publishConfig` per `$OPS/knowledge/design/npm-manifests.md`.

**Required:**

```json
{
  "name": "noodlestan/art-md",
  "private": true,
  "artDependencies": [
    {
      "type": "planning",
      "repository": "noodlestan/artificial-planning",
      "url": "https://github.com/noodlestan/artificial-planning.git",
      "directory": "art-md",
      "roles": ["primary"]
    }
  ]
}
```

Use the settled form from `$OPS/knowledge/design/art-dependencies.md`: every entry carries `type` and exactly one of `repository` (a repository slug) or `package` (a canonical npm name), a mandatory `url`, and `roles: ["primary"]` in the settled reciprocal form. `directory` is mandatory on package entries and is carried on a repository entry when the target is a location inside the target repository. Reciprocity is advisory (DECIDED): one-sided declarations can be legitimate and missing reciprocity never blocks.
