# Conventions: Package / Package Record

**Purpose:** Make each concrete package's identity and purpose explicit in its package record.

**Description:** These rules govern only `{package}/_records/package.art`; README, guide, license, manifest, and application or library rules remain owned by their respective conventions.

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

**Summary:** Record the package name and canonical name in the package record.

**Avoid:**

```md
## Package: Example

**Canonical Name:** `@scope/example`
```

**Prefer:**

```md
## Package: Example

**Name:** `example`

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

## Convention: Abstract Package Extension

**Summary:** Declare `@noodlestan/conventions-abstract-package` as the package convention's extension dependency.

**Avoid:**

```md
**Dependencies:** None.
```

**Prefer:**

```md
**Dependencies:**

- **Extension:** `@noodlestan/conventions-abstract-package`
```
