# Conventions: Abstract Package / Composition

**Purpose:** Make abstract package composition explicit and non-duplicative.

**Description:** These rules describe how a package-shaped unit extends broader conventions, references external ownership, and records the meaning of each dependency.

## Convention: Extension Dependency

**Summary:** Declare the broader package that an abstract package specialises.

**Avoid:**

```text
Specialised unit: framework package
Dependencies: none
```

**Prefer:**

```text
Specialised unit: framework package
Extension dependency: language package
```

## Convention: Reference Dependency

**Summary:** Link to externally owned package content instead of copying it.

**Avoid:**

```md
This unit includes a copied version of the repository conventions.
```

**Prefer:**

```md
This unit references the repository conventions owned by the repository package.
```

## Convention: Dependency Semantics

**Summary:** State whether each dependency extends, references, or supplies policy to the unit.

**Avoid:**

```yaml
dependencies:
  - package: conventions
    meaning: required
```

**Prefer:**

```yaml
dependencies:
  - package: conventions
    meaning: extension
  - package: deployment-policy
    meaning: policy-input
```
