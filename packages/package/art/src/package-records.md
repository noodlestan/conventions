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

**Required:**

```md
## Package: Example

**Purpose:** Define example package records.

**Description:** Records package identity and purpose.

**Dependency Set:**

- Dependency Set: Root Tools
- Dependency Set: Root Lint
```

Name one set per list entry, following `$OPS/knowledge/design/dependency-sets.md` §1; a comma-joined entry names no single set and cannot resolve.

## Convention: Package artDependencies

**Summary:** Declare package-level planning, implementation, or support relationships in the package manifest's `artDependencies` field, ordered after `publishConfig` per `$OPS/knowledge/design/npm-manifests.md`.

**Required:**

```json
{
  "name": "@art-md/parser",
  "publishConfig": {
    "access": "public"
  },
  "artDependencies": [
    {
      "type": "planning",
      "repository": "noodlestan/artificial-planning",
      "url": "https://github.com/noodlestan/artificial-planning.git",
      "directory": "art-md/libs/parser",
      "roles": ["primary"]
    }
  ]
}
```

Use the settled form from `$OPS/knowledge/design/art-dependencies.md`: every entry carries `type` and exactly one of `repository` (a repository slug) or `package` (a canonical npm name), a mandatory `url`, and `roles: ["primary"]` in the settled reciprocal form. `directory` is mandatory on package entries and is carried on a repository entry when the target is a location inside the target repository. The planning counterpart declares this package with `type: "implementation"` and `package: "@art-md/parser"`; reciprocity is advisory (DECIDED) and missing reciprocity never blocks.
