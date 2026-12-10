# Conventions: Guide / Identity

**Purpose:** Make a guide's governed resource and purpose unambiguous.

**Description:** Guide headings and record-derived identity text for repository, project, and package guides.

## Convention: Guide Heading

**Summary:** Use `# Guide: {Name}` for a repository or project guide, and use the governed package name when a package guide follows the package's established identity heading.

**Avoid:**

```md
# Notes
```

**Prefer:**

```md
# Guide: Art MD
```

## Convention: Record-Derived Identity

**Summary:** Copy the governed record's identity and purpose text into the guide without inventing a competing purpose.

**Avoid:**

```md
# Guide: Registry

> A general data project.
```

**Prefer:**

```md
# Guide: Registry

> Publish machine-consumable Noodlestan registry views as raw JSON endpoints.
```
