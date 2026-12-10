# Convention Package: Abstract Package

**Status:** Scaffold only.

**Purpose:** Define the abstract package shape, distinct from a concrete package. It applies to any package-shaped unit, including monorepo roots, leaf packages, planning artefacts, and code-only packages.

**Dependencies:** Extends `@noodlestan/conventions` only.

## Groups

### Package abstraction

- **Single responsibility** — A package-shaped unit owns one coherent concern, whether it is reusable, deployable, planning-only, or code-only.
- **Package boundary** — Keep the unit's owned resources and external resources distinguishable.
- **Package extension** — Specialised package conventions add to a broader package without restating it.
- **Package reference** — Shared material is referenced through its owner instead of copied.

### Stack neutrality

- **No assumed ecosystem** — The abstract package convention does not assume NPM, a language, a framework, or a build system.

### Validation

- **Ownership and dependency direction** — Reject duplicated ownership, dependency cycles, and dependencies on narrower concerns.
