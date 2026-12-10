# Conventions: Knowledge / Knowledge Layout

**Purpose:** Give every knowledge set one stable entry point and an unambiguous owner for each resource.

**Description:** The knowledge tree begins at `knowledge/index.md`; subject directories hold the documents they own rather than becoming an unindexed collection.

## Convention: Canonical Knowledge Entry Point

**Summary:** Use `knowledge/index.md` as the scannable entry point for a knowledge set.

**Avoid:**

```text
knowledge/
  overview.md
  design/
```

**Prefer:**

```text
knowledge/
  index.md
  overview.md
  design/
```

## Convention: Subject Directory Ownership

**Summary:** Keep a knowledge resource under the directory whose subject owns it.

**Avoid:**

```text
knowledge/
  design.md
  ux/
```

**Prefer:**

```text
knowledge/
  design/
    architecture.md
  ux/
    flow.md
```
