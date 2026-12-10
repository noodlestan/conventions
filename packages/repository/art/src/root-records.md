# Conventions: Repository / Root Records

**Purpose:** Make the repository boundary and its optional project relationship discoverable.

**Description:** These rules govern root repository records and their relationship to a distinct project record. Repository-record fields remain owned by the repository-record convention; project-record content remains owned by the project convention.

## Convention: Root Repository Record

**Summary:** Place the repository record at `_records/repository.art` at the repository root.

**Avoid:**

```text
records/repository.art
```

**Prefer:**

```text
_records/repository.art
```

## Convention: Optional Project Relationship

**Summary:** Record a project relationship only when the repository has a distinct project resource.

**Avoid:**

```md
## Repository: Planning Repository

**Owner:** Project: Planning Repository
```

**Prefer:**

```md
## Repository: Planning Repository

**Owner:** Project: Planning Programme
```

## Convention: Repository Record Metadata

**Summary:** Record applicable repository identity, ownership, privacy, workspace, toolchain, and package-file metadata.

**Avoid:**

```md
## Repository: Example

**Purpose:** Host the repository.
```

**Prefer:**

```md
## Repository: Example

**Purpose:** Host the repository.
**Owner:** Project: Example
**Canonical:** `example/example`
**Private:** `false`
**Workspaces:** None
**PackageFile:** package.json
```
