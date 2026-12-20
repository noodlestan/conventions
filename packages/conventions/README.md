# @noodlestan/conventions-conventions

> Keep convention packages coherent, composable, and verifiable.

Conventions for keeping convention packages consistently scaffolded and authored, with clear boundaries and relationships.

This package is part of the [Noodlestan Conventions](https://conventions.noodlestan.org) project.

## Installation

```bash
npm install @noodlestan/conventions-conventions
```

## Usage

Add the following to your project's agent instructions entry point, typically `AGENTS.md` or `_guide.md` when using [Art Domains](https://art-domains.noodlestan.org) agent harness.

```md
## Conventions

This repository follows strict conventions.

Read the convention entry points listed below and follow them when planning and executing work.

The following conventions apply to this package:

- `./node_modules/@noodlestan/conventions-conventions/art/index.md` — Convention Packages conventions.
- `./node_modules/@noodlestan/conventions-package/art/index.md` — Package conventions.
- `./node_modules/@noodlestan/conventions-knowledge/art/index.md` — Knowledge conventions.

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
