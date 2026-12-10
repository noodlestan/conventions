# Conventions: Convention Packages / Composition

**Purpose:** Compose convention packages without repeating inherited or externally owned content.

**Description:** Dependencies identify whether a package extends a broader convention or references content owned elsewhere.

## Convention: Explicit Extension Dependency

**Summary:** Declare a broader package as a dependency when a package specialises or constrains its conventions.

**Avoid:**

```json
{
  "name": "@example/conventions-framework",
  "dependencies": {}
}
```

**Prefer:**

```json
{
  "name": "@example/conventions-framework",
  "dependencies": {
    "@example/conventions-language": "1.0.0"
  }
}
```

## Convention: Explicit Reference Dependency

**Summary:** Declare a dependency when a package includes a resource described by convention content owned by another package.

**Avoid:**

```md
This package copies the deployment conventions from the deployment package.
```

**Prefer:**

```md
This package depends on the deployment package and links to its deployment conventions.
```

## Convention: No Duplicated Inheritance

**Summary:** Keep inherited rules in their owner and add only new or tighter rules in the depending package.

**Avoid:**

```md
<!-- copied from the base package -->

### Convention: Explicit Extension Dependency

Declare a broader package as a dependency.
```

**Prefer:**

```md
### Convention: Framework Module Boundary

Framework modules MUST expose the language package's public module boundary.
```
