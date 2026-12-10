# Conventions: Abstract Package

**Purpose:** Keep every package-shaped unit coherent, distinguishable, composable, and stack-neutral.

**Description:** Rules for identifying the abstract package boundary across monorepo roots, leaf packages, planning artefacts, and code-only units without prescribing a concrete ecosystem package.

## Principles

- A package-shaped unit owns one coherent concern.
- A boundary describes ownership without assuming publication or execution.
- Dependencies explain composition instead of hiding it.
- Concrete packaging policy belongs to a stack-specific owner.

## Conventions: Abstract Package / Scope

:READ `./src/scope.md` for expanded rules and examples.

- **Coherent Concern** – Give each package-shaped unit one coherent responsibility.
- **Owned Boundary** – Make owned resources distinguishable from external resources.
- **Abstract Unit Identity** – Identify the abstract unit separately from any concrete package wrapper.
- **Unit Classification** – Classify a package-shaped unit by the kind of resources it owns.

## Conventions: Abstract Package / Composition

:READ `./src/composition.md` for expanded rules and examples.

- **Extension Dependency** – Declare the broader package that an abstract package specialises.
- **Reference Dependency** – Link to externally owned package content instead of copying it.
- **Dependency Semantics** – State whether each dependency extends, references, or supplies policy.

## Conventions: Abstract Package / Neutrality

:READ `./src/neutrality.md` for expanded rules and examples.

- **Stack-Neutral Shape** – Describe package structure without assuming an ecosystem.
- **Concrete Policy Boundary** – Keep publication and tool policy in concrete package conventions.

## Conventions: Abstract Package / Validation

:READ `./src/validation.md` for expanded rules and examples.

- **Ownership Direction** – Keep ownership and dependency direction aligned with concern breadth.
- **Complete Abstract Validation** – Validate the unit boundary, classification, dependencies, and references together.
