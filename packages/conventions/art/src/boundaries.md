# Conventions: Convention Packages / Boundaries

**Purpose:** Keep every rule, dependency, and policy within its owning boundary.

**Description:** Guidance for deciding which package owns a rule and where external policy belongs.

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

**Summary:** Define package boundaries by a distinct purpose and coherent set of outcomes, not document size or implementation technology.

**Avoid:**

```text
packages/small-rules/
packages/large-rules/
```

**Prefer:**

```text
packages/typescript/  # TypeScript source conventions
packages/typescript-testing/  # TypeScript testing conventions extending TypeScript
packages/solidjs/     # SolidJS-specific conventions extending JSX
packages/scss/        # SCSS component-style conventions
```

## Convention: No Duplicated Inheritance

**Summary:** Keep inherited rules in their owner and add only new or tighter rules in the depending package.

**Avoid:**

```md
<!-- copied from the base package -->

### Convention: Copied Rule

Copied from the base package.
```

**Prefer:**

```md
### Convention: Framework Module Boundary

Framework modules MUST expose the language package's public module boundary.
```

## Convention: Convention Dependency Direction

**Summary:** Point each direct convention dependency from the specialized package to its base or required package.

**Avoid:**

```text
@noodlestan/conventions-typescript -> @noodlestan/conventions-solidjs
```

**Prefer:**

```text
@noodlestan/conventions-solidjs -> @noodlestan/conventions-jsx
```

## Convention: Policy Separation

**Summary:** State reader-facing outcomes as conventions; keep tool commands, flags, and enforcement configuration in their owning tool or repository.

**Avoid:**

```md
## Convention: Formatting

Run the formatter with these exact configuration flags.
```

**Prefer:**

```md
## Convention: Public Module Boundary

Import through the module entry point so consumers cannot depend on private paths.
```
