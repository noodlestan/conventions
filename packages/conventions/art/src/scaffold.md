# Conventions: Convention Packages / Scaffold

**Purpose:** Give convention packages a coherent structure on top of the generic package scaffold.

**Description:** Guidance for package shape, index navigation, and dependency declarations.

## Convention: Package Scaffold Extension

**Summary:** Extend `@noodlestan/conventions-package` and add only convention-specific requirements without restating its baseline rules.

**Avoid:**

```text
Convention package rules repeat the generic package's root-resource,
knowledge-core, package-record, guide, and README requirements.
```

**Prefer:**

```text
Dependency: @noodlestan/conventions-package
Relationship: Extends
Additional scope: convention indexes and group sources
```

## Convention: Index Scope

**Summary:** Make `art/index.md` a scannable navigation entry point, with package Purpose and Description in the README and Principles in `knowledge/overview.md`.

**Avoid:**

```md
# Conventions: Example

**Purpose:** Describe the package.

**Description:** List package topics.

## Principles

- Restate each group's Purpose.
```

**Prefer:**

```md
# Conventions: Example

## Conventions: Example / Group

:READ `./src/group.md` for expanded rules and examples.

- **Rule Name** – One-line rule summary.
```

## Convention: Sync Dependencies in Record, Manifest and README

**Summary:** Using the package record as the source of truth, list every direct dependency in `package.json` and every direct or inherited convention in the README Usage section.

**Required:**

```text
record:   source of truth: @noodlestan/conventions-package
manifest: dependencies: { "@noodlestan/conventions-package": "0.1.0" }
README:   Usage lists conventions-conventions (own), conventions-package (direct),
          conventions-knowledge (inherited)
```
