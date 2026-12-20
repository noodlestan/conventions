# Conventions: Package / README

**Purpose:** Make the package README predictable and actionable.

**Description:** Guidance for README structure and record-derived content.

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

## Convention: Contents Summary

**Summary:** List the governed resource's discoverable packages, applications, or entry points when it contains multiple units.

**Avoid:**

```md
## Packages

This repository contains several packages.
```

**Prefer:**

```md
## Packages

- [`@scope/core`](./libs/core/README.md) — Core runtime.
- [`@scope/cli`](./cli/README.md) — Command-line tools.
```

## Convention: Authoritative Links

**Summary:** Link deeper documentation and related resources to their authoritative locations.

**Avoid:**

```md
## Links

- Docs: `https://example.test`
- Project: `../../project`
```

**Prefer:**

```md
## Quick Links

- [Documentation](https://docs.example.test)
- [Project repository](https://github.com/example/project)
```

## Convention: Development Commands

**Summary:** Document the commands contributors use to develop and verify the governed resource.

**Avoid:**

```md
## Development

Install dependencies and run the tests.
```

**Prefer:**

```md
## Development

- `npm run dev` — Watch for changes.
- `npm run ci` — Run lint, build, and tests.
```

## Convention: License Presentation

**Summary:** Present the applicable license and copyright with a link to the license text.

**Avoid:**

```md
## License

MIT.
```

**Prefer:**

```md
## License

Copyright (c) 2026 [Noodlestan](https://noodlestan.org/).

Published under an [MIT license](https://noodlestan.mit-license.org/).
```
