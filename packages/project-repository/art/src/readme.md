# Conventions: Project Repository / README

> Extends and overrides `@noodlestan/conventions-repository`.

**Purpose:** Make the project's composition visible from the repository README.

**Description:** Guidance for the packages and entry points listed in a project-hosting repository README.

## Convention: Project Contents Summary

**Summary:** List the project's packages and entry points in the repository README's Packages section.

**Avoid:**

```md
## Packages

This repository hosts a project.
```

**Prefer:**

```md
## Packages

- [`@scope/core`](./libs/core/README.md) — Core runtime.
- [`@scope/cli`](./cli/README.md) — Command-line tools.
```
