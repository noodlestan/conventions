# Conventions: Repository / Root Alignment

**Purpose:** Keep the root repository scaffold coherent as resources change.

**Description:** These rules require root records, declared resources, the root manifest when present, and adopted convention references to agree. They do not define the content of those resources.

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

## Convention: Adopted Convention References

**Summary:** Reference adopted convention packages from the root guide instead of copying their rules.

**Avoid:**

```md
## Conventions

Repository-specific copies of package and TypeScript rules.
```

**Prefer:**

```md
## Conventions

- `node_modules/@noodlestan/conventions-package/art/index.md`
- `node_modules/@noodlestan/conventions-typescript/art/index.md`
```
