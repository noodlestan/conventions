# Conventions: Project Package / Ownership

**Purpose:** Make the project that owns a package and its project relationship discoverable.

**Description:** These rules add project context to the generic package record. Repository and namespace meanings remain owned by repository conventions and the authoritative project records.

## Convention: Project Owner

**Summary:** Identify the owning project in the package record with an explicit `Owner: Project: {name}` field.

**Avoid:**

```md
**Owner:** Noodlestan Collective
```

**Prefer:**

```md
**Owner:** Project: Art MD
```

## Convention: Project Relationship

**Summary:** Record the owning project's repository or namespace relationship when that relationship is defined by the project records.

**Avoid:**

```md
**Owner:** Project: Art MD
```

**Prefer:**

```md
**Owner:** Project: Art MD
**Repository:** Repository: Art MD
```
