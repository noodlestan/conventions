# @noodlestan/conventions-project-repository

> Define NPM-managed project-repository conventions for a repository that serves as a project's implementation or planning home.

NPM-specific conventions for a project repository's identity, root scaffold and resources, project/repository relationships, and project-level lifecycle and planning boundaries.

This package is part of the [Noodlestan Conventions](https://conventions.noodlestan.org) project.

## Installation

```bash
npm install @noodlestan/conventions-project-repository
```

## Usage

Add the following to your project's agent instructions entry point, typically `AGENTS.md` or `_guide.md` when using [Art Domains](https://art-domains.noodlestan.org) agent harness.

```md
## Conventions

This repository follows strict conventions.

Read the convention entry points listed below and follow them when planning and executing work.

The following conventions apply to this package:

- `./node_modules/@noodlestan/conventions-project-repository/art/index.md` — Project Repository conventions.
- `./node_modules/@noodlestan/conventions-knowledge/art/index.md` — Knowledge conventions.
- `./node_modules/@noodlestan/conventions-npm-manifest/art/index.md` — NPM Manifest conventions.
- `./node_modules/@noodlestan/conventions-repository/art/index.md` — Repository conventions.
- `./node_modules/@noodlestan/conventions-package/art/index.md` — Package conventions.

In case of ambiguity or conflict applying conventions, follow links from the convention indexes to extended convention files and read the examples there for what to follow and what to avoid.
```

## Development

Make sure you read the [Noodlestan Conventions README](../../README.md) first.

### Scripts

- **$** `npm run lint` — Check package formatting and conventions
- **$** `npm run lint:fix` — Fix package formatting issues
- **$** `npm run ci` — Run package CI checks

## License

Copyright (c) 2026 [Noodlestan](https://noodlestan.org/).

Published under an [MIT license](https://noodlestan.mit-license.org/).
