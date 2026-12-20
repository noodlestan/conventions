# Conventions: Repository / README

**Purpose:** Make the repository README predictable and actionable.

**Description:** Guidance for README identity, contents, development commands, and licensing.

## Convention: README Heading

**Summary:** Use the governed resource's canonical public name as the README heading.

**Avoid:**

```md
# A useful collection
```

**Prefer:**

```md
# Art MD
```

## Convention: Record-Derived Introduction

**Summary:** Copy the applicable record's `Purpose` and `Description` into the README introduction.

**Avoid:**

```md
# Art MD

> A vague slogan.
```

**Prefer:**

```md
# Art MD

> Host and manage the Art MD packages and tools.

Monorepo containing the Art MD roadmap, knowledge, and library source code.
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
- Docs: `https://example.test`
- Project: `../../project`
```

**Prefer:**

```md
This package is part of the [Art MD](https://art-md.noodlestan.org) project.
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

### Scripts

- **$** `npm run lint` — Check formatting, lint, and type check
- **$** `npm run ci` — Run CI pipeline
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
