# Conventions: Convention Packages / Knowledge

**Purpose:** Make a package's principles and convention relationships clear to its readers.

**Description:** Guidance for synthesising group purposes and declaring direct dependencies.

## Convention: Overview Principles

**Summary:** Make `knowledge/overview.md` principles synthesize group purposes and clarify their relationships instead of restating each purpose.

**Avoid:**

```md
## Principles

- Give every rule one owner.
- Extend or reference existing conventions.
- Keep package structure predictable.
```

**Prefer:**

```md
## Principles

- Clear ownership and explicit dependency direction let specialized packages compose shared rules without duplication.
- Consistent package structure keeps those relationships clear to contributors and consumers.
```

## Convention: Overview Dependencies

**Summary:** Make `knowledge/overview.md` account for every direct manifest dependency, classified as `Extends` or `Requires`.

**Required:**

```md
## Dependencies

- **Extends** `@noodlestan/conventions-typescript` — inherits the TypeScript conventions specialized for tests.
```

`Extends` identifies inherited and specialized rules. `Requires` identifies a convention needed to apply this package's rules without inheriting or specializing that convention. When there are no direct convention dependencies:

```md
## Dependencies

- None.
```
