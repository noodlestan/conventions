# Conventions: Repository / Root Records

**Purpose:** Make the repository boundary discoverable from its root record.

**Description:** Guidance for the root repository record and its identity metadata. Project-record content remains owned by the project-repository conventions.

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
