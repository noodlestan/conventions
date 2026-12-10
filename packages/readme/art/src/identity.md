# Conventions: README / Identity

**Purpose:** Give a README a stable identity and record-derived introduction.

**Description:** These rules govern only the README heading, tagline, and introductory purpose and description; record ownership remains with the applicable project or package record.

## Convention: README Heading

**Summary:** Use the governed resource's canonical public name as the README heading.

**Avoid:**

```md
# A useful collection
```

**Prefer:**

```md
# @scope/package
```

## Convention: Record-Derived Introduction

**Summary:** Copy the applicable record's `Purpose` and `Description` into the README introduction.

**Avoid:**

```md
# @scope/package

> A vague slogan.
```

**Prefer:**

```md
# @scope/package

> Define package records for concrete packages.

Conventions for package identity, purpose, and description.
```
