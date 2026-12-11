# Conventions: Library

**Purpose:** Keep reusable libraries identifiable, consumable through a stable public boundary, and honest about delivery and compatibility.

**Description:** Library-only rules for reusable capability identity, source/build/export and published-file alignment, and explicit runtime constraints. Generic package, repository, guide, README, license, knowledge, manifest, and application rules remain owned by referenced packages.

## Principles

- A library record states the reusable capability and intended consumers.
- The public API is one boundary across source, build, exports, manifest, and usage documentation.
- Implementation, test, generated, and published outputs remain distinguishable.
- Compatibility claims describe constraints consumers can rely on.

## Conventions: Library / Identity

:READ `./src/identity.md` for expanded rules and examples.

- **Reusable Capability** – State the reusable capability and intended consumers rather than describing the library as merely source code.

## Conventions: Library / Public Boundary

:READ `./src/public-boundary.md` for expanded rules and examples.

- **Public Entry Alignment** – Align source entry points, build outputs, manifest exports, and documented imports.
- **Private Implementation Boundary** – Keep implementation modules outside the supported public API unless explicitly exported.

## Conventions: Library / Delivery

:READ `./src/delivery.md` for expanded rules and examples.

- **Published Output Selection** – Publish only the source, declarations, build output, and documentation required by consumers.
- **Compatibility Contract** – State the runtime and consumer constraints the library supports.
