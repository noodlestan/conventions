# Conventions: Convention Packages

**Purpose:** Keep convention packages coherent, composable, and verifiable.

**Description:** Rules for assigning ownership, declaring dependencies, authoring package content, and validating the complete package resource.

## Principles

- Give every rule one owner.
- Extend or reference existing conventions instead of copying them.
- Keep generic structure separate from stack-specific policy.
- Validate the package as a whole before release.

## Conventions: Convention Packages / Ownership

:READ `./src/ownership.md` for expanded rules and examples.

- **Single Rule Owner** – Assign each convention to exactly one package.
- **Responsibility Boundary** – Split packages by coherent responsibility rather than document size or incidental technology.
- **Index and Source Agreement** – Keep the index and expanded source documents in one-to-one agreement.

## Conventions: Convention Packages / Composition

:READ `./src/composition.md` for expanded rules and examples.

- **Explicit Extension Dependency** – Declare a broader package when specialising its conventions.
- **Explicit Reference Dependency** – Link to externally owned convention content without copying it.
- **No Duplicated Inheritance** – Reject copied rules and duplicate ownership across composed packages.

## Conventions: Convention Packages / Authoring

:READ `./src/authoring.md` for expanded rules and examples.

- **Standard Package Anatomy** – Scaffold every package with the required guide, records, content, and metadata files.
- **One Convention Outcome** – State one observable outcome per convention and put its explanation in the source group.
- **Avoid and Prefer Pair** – Show the smallest contrasting example for each non-absolute rule.

## Conventions: Convention Packages / Validation

:READ `./src/validation.md` for expanded rules and examples.

- **Complete Resource Validation** – Validate records, layout, references, metadata, and content together.
- **Policy Separation** – Keep deterministic enforcement in the policy-owning tool or repository.
- **Missing Policy Request** – Request an authoritative example before encoding an absent required policy.
