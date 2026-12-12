# Conventions: Convention Packages

## Conventions: Convention Packages / Scaffold

:READ `./src/scaffold.md` for expanded rules and examples.

- **Package Scaffold Extension** – Extend `@noodlestan/conventions-package` and add only convention-specific requirements without restating its baseline rules.
- **Index Scope** – Make `art/index.md` a scannable navigation entry point, with package Purpose and Description in the README and Principles in `knowledge/overview.md`.
- **Sync Dependencies in Record, Manifest and README** – Using the package record as the source of truth, list every direct dependency in `package.json` and every direct or inherited convention in the README Usage section.

## Conventions: Convention Packages / Authoring

:READ `./src/authoring.md` for expanded rules and examples.

- **Group Purpose and Description** – State the outcome a group delivers in its `Purpose` and the scope it covers in its `Description`, without enumerating its rules.
- **One Convention Outcome** – State one observable outcome per convention and split rules that require separate outcomes.
- **Mandatory Examples** – Give each convention at least one of `Avoid`, `Prefer`, `Forbidden`, or `Required`; `Avoid` and `Forbidden` may repeat. Add a `Note` only when the rationale is obscure.
- **Verbatim Index Entry** – When the source summary is up to 200 characters, copy it verbatim into the index entry.
- **Condensed Index Entry** – When a source summary exceeds 200 characters, condense it only enough to fit, keeping its condition, outcome, and exceptions.

## Conventions: Convention Packages / Boundaries

:READ `./src/boundaries.md` for expanded rules and examples.

- **Single Rule Owner** – Assign every convention to exactly one package and treat that package as its authoritative source.
- **Responsibility Boundary** – Define package boundaries by a distinct purpose and coherent set of outcomes, not document size or implementation technology.
- **No Duplicated Inheritance** – Keep inherited rules in their owner and add only new or tighter rules in the depending package.
- **Convention Dependency Direction** – Point each direct convention dependency from the specialized package to its base or required package.
- **Policy Separation** – State reader-facing outcomes as conventions; keep tool commands, flags, and enforcement configuration in their owning tool or repository.

## Conventions: Convention Packages / Knowledge

:READ `./src/knowledge.md` for expanded rules and examples.

- **Overview Principles** – Make `knowledge/overview.md` principles synthesize group purposes and clarify their relationships instead of restating each purpose.
- **Overview Dependencies** – Make `knowledge/overview.md` account for every direct manifest dependency, classified as `Extends` or `Requires`.
