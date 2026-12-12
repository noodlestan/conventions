# Conventions: Package / Package Records

**Purpose:** Make each concrete package's identity and purpose explicit in its package record.

**Description:** These rules govern only `{package}/_records/package.art`; scaffold, guide, and README requirements are covered by separate groups, while license, manifest, and package-type policies remain with their respective owners.

## Convention: Package Record Presence

**Summary:** Create `{package}/_records/package.art` as the concrete package's identity record.

**Avoid:**

```text
packages/example/package.json
```

**Prefer:**

```text
packages/example/_records/package.art
```

## Convention: Package Identity

**Summary:** Record the canonical name; derive the package name from the text after the record kind heading.

**Avoid:**

```md
## Module

**Canonical Name:** `@scope/example`
```

**Prefer:**

```md
## Package: Example

**Canonical Name:** `@scope/example`
```

## Convention: Authoritative Purpose

**Summary:** Keep the package's authoritative `Purpose` and `Description` fields in its package record.

**Avoid:**

```md
## Package: Example

**Purpose:** See the README.
```

**Prefer:**

```md
## Package: Example

**Purpose:** Define example package records.

**Description:** Records package identity and purpose.
```
