# Conventions: Project Package / Location

**Purpose:** Make a project package's location and project integration resolvable.

**Description:** These rules record where a package lives and keep its local context connected to the owning project. Generic repository layout and guide structure remain owned by referenced conventions.

## Convention: Project Package Path

**Summary:** Record the package path relative to the owning project or repository in the package record.

**Avoid:**

```md
**Path:** `package/`
```

**Prefer:**

```md
**Path:** `libs/parser/`
```

## Convention: Project Integration

**Summary:** Keep the package guide and package record at the package path named by the owning project resources.

**Avoid:**

```text
Project guide: packages/parser/_guide.md
Package record: libs/parser/_records/package.art
```

**Prefer:**

```text
Package guide: libs/parser/_guide.md
Package record: libs/parser/_records/package.art
```
