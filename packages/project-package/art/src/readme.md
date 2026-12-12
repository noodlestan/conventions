# Conventions: Project Package / README

> Extends and overrides `@noodlestan/conventions-package`.

**Purpose:** Make the owning project visible from the package README.

**Description:** Guidance for the project link in a project-owned package README.

## Convention: Project Link

**Summary:** Link the owning project from the package README introduction.

**Avoid:**

```md
# @scope/package

> A useful package.
```

**Prefer:**

```md
# @scope/package

> Parse Art modules for library consumers.

This package is part of the [Art MD](https://art-md.noodlestan.org) project.
```
