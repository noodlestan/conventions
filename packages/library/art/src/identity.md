# Conventions: Library / Identity

**Purpose:** Make a library's reusable capability and intended consumers discoverable.

**Description:** This group covers library-specific purpose and consumer identity. Generic package identity and README structure remain owned by the package and README conventions.

## Convention: Reusable Capability

**Summary:** State the reusable capability and intended consumers in the package record and README.

**Avoid:**

```md
**Purpose:** Host source code.
```

**Prefer:**

```md
**Purpose:** Parse context files for Art MD tooling and library consumers.

**Description:** Provides parser APIs for applications and other libraries.
```
