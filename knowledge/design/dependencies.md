# Design: Convention Dependencies

**Purpose:** Define how one convention package extends or requires another.

## Relationship Types

- **Extends** — a specialized convention package inherits a broader package's rules and may add or constrain them.
- **Requires** — a convention package needs another package for its own rules to be applied, without specializing that package.

## Rules

- Declare every direct convention dependency as a runtime dependency in `package.json`.
- List the same direct dependencies in `knowledge/overview.md`, classifying each as `Extends` or `Requires`.
- Explain the inherited scope for each extension and why each required package is needed; state `None` when there are no direct dependencies.
- Use `Extends` only when the package inherits and specializes a broader package's rules.
- Use `Requires` when the dependency is necessary to apply the package's own rules, but those rules do not extend it.
- Point each relationship from the dependent convention package to its base or required package; avoid cycles.
- Keep repository authoring/tooling conventions in the repository's `devDependencies`, not in published convention-package dependencies.

## Validation

Check that manifest and overview dependency names agree, relationship types are accurate, and all dependencies resolve.
