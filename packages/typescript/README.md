# @noodlestan/conventions-typescript

> Standardize TypeScript source code across projects.

Conventions for TypeScript source code, filesystem rules, control flow, naming and formatting conventions.

This package is part of the [Noodlestan Conventions](https://conventions.noodlestan.org) project.

## Installation

```bash
npm install @noodlestan/conventions-typescript
```

## Usage

Add the following to your project's agent instructions entry point, typically `AGENTS.md` or `_guide.md` when using [Art Domains](https://art-domains.noodlestan.org) agent harness.

```md
## Conventions

This repository follows strict conventions.

Read the convention indexes listed below and follow them when planning and executing work.

- `./node_modules/@noodlestan/conventions-typescript/art/index.md` — TypeScript conventions.

In case of ambiguity or conflict applying conventions, follow links from the convention indexes to extended convention files and read the examples there for what to follow and what to avoid.
```

## Development

Make sure you read the [Noodlestan Conventions README](../../README.md) first.

### Scripts

- **$** `npm run lint` — Check formatting, lint, and type check
- **$** `npm run lint:fix` — Fix formatting and lint issues
- **$** `npm run ci` — Run CI pipeline

## License

Copyright (c) 2026 [Noodlestan](https://noodlestan.org/).

Published under an [MIT license](https://noodlestan.mit-license.org/).
