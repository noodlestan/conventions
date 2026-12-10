# Design: Convention Dependencies

**Purpose:** Define how convention packages compose without repeating ownership or stack-specific policy.

## Dependency Kinds

- **Extension** — a package specialises a broader package and inherits its rules transitively.
- **Reference** — a package requires another convention to describe a resource it includes; it links to that owner instead of restating its contents.
- **Policy input** — a package uses an external policy as an authoring or validation source; the policy remains owned by its source repository.

## Rules

- Declare every package dependency in the manifest and package record.
- Use the nearest common package as the owner of shared rules.
- Never copy a base convention into an extending package.
- Keep generic resource structure independent from stack-specific policies.
- A scaffold or plan must identify unresolved policy inputs and request an authoritative example when the required policy is absent.
- Validation checks ownership, dependency direction, references, required files, and policy applicability together.

## Dependency Direction

Dependencies flow from specific concerns to broader reusable concerns. Extension and reference dependencies may be transitive, but a package must not introduce a cycle or depend on a narrower concern merely to reuse one rule.
