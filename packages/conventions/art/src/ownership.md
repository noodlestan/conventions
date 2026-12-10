# Conventions: Convention Packages / Ownership

**Purpose:** Keep each convention and package responsibility unambiguous.

**Description:** Ownership rules prevent conflicting definitions and keep shared material in the nearest common package.

## Convention: Single Rule Owner

**Summary:** Assign every convention to exactly one package and treat that package as its authoritative source.

**Avoid:**

```md
### Convention: Explicit Names

Owned by both the generic and TypeScript packages.
```

**Prefer:**

```md
### Convention: Explicit Names

Owned by the generic package; specialised packages reference or extend it.
```

## Convention: Responsibility Boundary

**Summary:** Split packages by coherent responsibility rather than document size or incidental technology.

**Avoid:**

```text
packages/small-rules/
packages/large-rules/
```

**Prefer:**

```text
packages/conventions/
packages/typescript/
```

## Convention: Index and Source Agreement

**Summary:** List every source convention once in its group index and give every index entry one matching source convention.

**Avoid:**

```md
### Conventions: Package / Naming

- **Explicit Names** – Use explicit names.
```

```md
### Convention: Different Name
```

**Prefer:**

```md
### Conventions: Package / Naming

- **Explicit Names** – Use explicit names.
```

```md
### Convention: Explicit Names
```
