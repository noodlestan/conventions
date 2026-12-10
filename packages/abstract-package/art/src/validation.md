# Conventions: Abstract Package / Validation

**Purpose:** Detect incoherent abstract package boundaries and misleading dependencies.

**Description:** Validation checks the unit's concern, ownership boundary, classification, dependency meaning, and references without importing concrete stack policy.

## Convention: Ownership Direction

**Summary:** Keep dependencies directed from narrower concerns toward broader reusable concerns.

**Avoid:**

```text
generic package -> leaf framework package -> generic package
```

**Prefer:**

```text
leaf framework package -> generic package
```

## Convention: Complete Abstract Validation

**Summary:** Validate the unit boundary, classification, dependencies, and references together.

**Avoid:**

```text
Validation: the directory exists.
```

**Prefer:**

```text
Validation: concern + boundary + unit kind + dependency meaning + references.
```
