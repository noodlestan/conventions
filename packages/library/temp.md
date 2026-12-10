# Convention Package: Library

**Status:** Scaffold only.

**Purpose:** Define library-specific additions to the concrete package scaffold.

**Dependencies:** Extends `@noodlestan/conventions-package`; references guide, README, license, knowledge, and the applicable manifest convention.

## Groups

### Library boundary

- **Library identity** — State the reusable capability and intended consumers.
- **Public boundary** — Align exported entry points, public contracts, manifest exports, README usage, and published files.
- **Private boundary** — Keep implementation details outside the supported public API.

### Library delivery

- **Build and test outputs** — Keep source, tests, generated output, and published files distinct.
- **Compatibility statement** — Record supported runtime and consumer constraints.

## Examples

See `examples.md`.
