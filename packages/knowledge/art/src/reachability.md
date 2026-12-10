# Conventions: Knowledge / Reachability

**Purpose:** Make the indexed knowledge tree verifiable in both directions.

**Description:** Index links must resolve to real resources, and resources owned by the knowledge set must be discoverable through an index rather than stranded on disk.

## Convention: Indexed Resource Existence

**Summary:** Ensure every indexed resource exists at its declared path.

**Avoid:**

```md
- [design/missing.md](design/missing.md) — Planned design
```

**Prefer:**

```text
knowledge/
  design/
    data.md
```

```md
- [design/data.md](design/data.md) — Data design
```

## Convention: Owned Resource Reachability

**Summary:** Ensure every owned knowledge resource is reachable from an index.

**Avoid:**

```text
knowledge/
  index.md
  overview.md
  design/
    data.md
```

```md
## Documents

- [overview.md](overview.md) — System orientation
```

**Prefer:**

```md
## Design Documents

- [design/data.md](design/data.md) — Data design
```
