# Conventions: Repository / Root Alignment

**Purpose:** Keep the root repository scaffold coherent as resources change.

**Description:** Root records, declared resources, and the root manifest must agree. Shared conventions are governed by the Guide group.

## Convention: Root Resource Alignment

**Summary:** Keep root records, the root manifest when present, and declared root resources mutually consistent.

**Avoid:**

```text
Guide: _guide.md
Manifest: package.json
Layout: knowledge/
Files: knowledge/  # absent
```

**Prefer:**

```text
Guide: _guide.md
Manifest: package.json
Layout: knowledge/
Files: knowledge/  # present
```
