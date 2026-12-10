# Conventions: README / Adoption and Links

**Purpose:** Give readers a clear path to use the governed resource and find its authoritative details.

**Description:** These rules govern installation or first-use guidance, multi-unit contents, and links to deeper documentation or related resources.

## Convention: Adoption Entry Point

**Summary:** Show the first command or reading step a consumer needs to adopt the resource.

**Avoid:**

```md
## Usage

See the documentation.
```

**Prefer:**

````md
## Installation

```bash
npm install @scope/package
```

## Usage

Read `art/index.md` first.
````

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
