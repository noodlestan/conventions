# Conventions: README / Development and License

**Purpose:** Make contributor commands and license presentation easy to find.

**Description:** These rules govern development instructions and the README's compact license notice; the license package owns license-file rules and text.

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

Published under a [MIT license](https://noodlestan.mit-license.org/).
```
