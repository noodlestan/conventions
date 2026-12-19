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

**Summary:** Record applicable repository identity, ownership, workspace, toolchain, and package-file metadata.

**Required:**

```md
## Repository: Example

**Purpose:** Host the repository.

**Owner:** Project: Example

**Canonical:** `example/example`

**Workspaces:** None

**PackageFile:** package.json
```
