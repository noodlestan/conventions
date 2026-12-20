# @noodlestan/conventions-solidjs

> SolidJS-specific conventions.

Conventions for SolidJS, extending JSX conventions.

This package is part of the [Noodlestan Conventions](https://conventions.noodlestan.org) project.

## Installation

```bash
npm install @noodlestan/conventions-solidjs
```

## Usage

Add the following to your project's agent instructions entry point, typically `AGENTS.md` or `_guide.md` when using [Art Domains](https://art-domains.noodlestan.org) agent harness.

```md
## Conventions

This repository follows strict conventions.

Read the convention entry points listed below and follow them when planning and executing work.

The following conventions apply to this package:

- `./node_modules/@noodlestan/conventions-solidjs/art/index.md` — SolidJS conventions.
- `./node_modules/@noodlestan/conventions-jsx/art/index.md` — JSX conventions.
- `./node_modules/@noodlestan/conventions-typescript/art/index.md` — Typescript conventions.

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
