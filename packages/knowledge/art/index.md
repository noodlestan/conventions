# Conventions: Knowledge

## Conventions: Knowledge / Layout

:READ `./src/layout.md` for expanded rules and examples.

- **Mandatory Knowledge Core** – Require `knowledge/index.md` and `knowledge/overview.md`; all other knowledge resources are optional.
- **Subject Directory Ownership** – Keep a knowledge resource under the directory whose subject owns it.
- **Purpose-Based Index Groups** – Group indexed resources by their kind and reading purpose.
- **Focused Group Boundaries** – Keep each index group limited to one resource kind or closely related purpose.
- **Indexed Resource Existence** – Ensure every indexed resource exists at its declared path.
- **Owned Resource Reachability** – Ensure every owned knowledge resource is reachable from an index.

## Conventions: Knowledge / Core Documents

:READ `./src/core-documents.md` for expanded rules and examples.

- **Overview Orientation** – Use `knowledge/overview.md` to orient readers to purpose, definitions, boundaries, and use cases.
- **Component Inventory** – Use `knowledge/components.md` to identify component responsibilities, relationships, and package links.
- **Durable Principles** – Use `knowledge/principles.md` to state constraints that persist across implementations.
- **Consumer Inventory** – Use `knowledge/consumers.md` to identify who relies on the knowledge set and how they use it.

## Conventions: Knowledge / Authoring

:READ `./src/authoring.md` for expanded rules and examples.

- **Focused Design Documents** – Give each design document one architecture or implementation concern.
- **Controlled Redundancy** – Keep documents independent: overviews may summarise and design documents may expand ADRs, but no other redundancy is allowed.
- **No Transient State** – Keep short-lived work state out of knowledge documents.
- **No Historical Record** – State the current design as if it had always been so: delete revoked ADRs and remove references to superseded designs.

## Conventions: Knowledge / Architectural Decisions

:READ `./src/adrs.md` for expanded rules and examples.

- **ADR Shape** – Make status and decision mandatory in an ADR; context and consequences are optional.
- **ADR Wording** – State the decision in prose with minimal usage of symbols, rather than symbol-only fragments or symbol-heavy prose.
- **ADRs Grouped by Topic** – Group ADRs under a topic file so related decisions stay together.
- **ADR Scope** – Reserve ADRs for architectural decisions; put design decisions in a design document.
