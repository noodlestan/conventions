# Conventions: Knowledge

**Purpose:** Keep repository and package knowledge coherent, focused, and reachable.

**Description:** Rules for knowledge entry points, index groups, core documents, design and UX documents, architectural decisions, and ownership-aware reachability.

## Principles

- Give each knowledge resource one owner.
- Make the index a faithful map of the knowledge tree.
- Keep orientation, architecture, decisions, and UX concerns distinct.
- Prefer explicit links and dependencies over duplicated content.

## Conventions: Knowledge / Knowledge Layout

:READ `./src/knowledge-layout.md` for expanded rules and examples.

- **Canonical Knowledge Entry Point** – Use `knowledge/index.md` as the scannable entry point for a knowledge set.
- **Subject Directory Ownership** – Keep knowledge resources under the directory whose subject owns them.

## Conventions: Knowledge / Index Groups

:READ `./src/index-groups.md` for expanded rules and examples.

- **Purpose-Based Index Groups** – Group indexed resources by their kind and reading purpose.
- **Focused Group Boundaries** – Keep each index group limited to one resource kind or closely related purpose.

## Conventions: Knowledge / Core Documents

:READ `./src/core-documents.md` for expanded rules and examples.

- **Overview Orientation** – Use an overview to orient readers to purpose, definitions, boundaries, and use cases.
- **Component Inventory** – Use components to identify responsibilities, relationships, and package links.
- **Durable Principles** – Use principles to state constraints that persist across implementations.

## Conventions: Knowledge / Design and UX

:READ `./src/design-ux.md` for expanded rules and examples.

- **Focused Design Concern** – Give each design document one architecture or implementation concern.
- **Goal-Centred UX** – Give each UX document user goals, flows, states, and accessibility concerns.

## Conventions: Knowledge / Architectural Decisions

:READ `./src/adrs.md` for expanded rules and examples.

- **Decision Record Context** – Record the context that makes an adopted architectural decision necessary.
- **Decision Record Consequences** – Record the status, decision, and consequences of an adopted choice.

## Conventions: Knowledge / Reachability

:READ `./src/reachability.md` for expanded rules and examples.

- **Indexed Resource Existence** – Ensure every indexed resource exists at its declared path.
- **Owned Resource Reachability** – Ensure every owned knowledge resource is reachable from an index.
