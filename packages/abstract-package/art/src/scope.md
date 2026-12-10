# Conventions: Abstract Package / Scope

**Purpose:** Give every package-shaped unit a coherent and inspectable boundary.

**Description:** These rules define the abstract package as a unit of owned resources, independently of whether that unit is published, executable, planned, or composed into a larger repository.

## Convention: Coherent Concern

**Summary:** Give each package-shaped unit one coherent responsibility.

**Avoid:**

```text
packages/shared/
  plans/
  source/
  unrelated-releases/
```

**Prefer:**

```text
packages/plans/
  plans/
```

## Convention: Owned Boundary

**Summary:** Make resources owned by the unit distinguishable from resources owned elsewhere.

**Avoid:**

```text
Unit: rules and the same rules copied from another owner
```

**Prefer:**

```text
Unit: rules
External owner: shared naming rules
```

## Convention: Abstract Unit Identity

**Summary:** Identify the abstract package unit separately from any concrete package wrapper.

**Avoid:**

```text
Abstract unit = npm package
```

**Prefer:**

```text
Abstract unit: reusable design rules
Concrete wrapper: npm package that distributes those rules
```

## Convention: Unit Classification

**Summary:** Classify each package-shaped unit by the kind of resources it owns.

**Avoid:**

```text
All package-shaped units: deployable leaf packages
```

**Prefer:**

```text
Monorepo root: coordinates child units
Leaf package: owns one distributable concern
Planning artefact: owns plans or decisions
Code-only unit: owns source without package metadata
```
