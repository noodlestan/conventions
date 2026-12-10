# Convention Package: Conventions

**Status:** Scaffold only.

**Purpose:** Meta-conventions for authoring, composing, scaffolding, and validating convention packages.

**Dependencies:** None. This is the root convention package.

## Groups

### Ownership

- **One owner** — Give every rule exactly one owning package.
- **Responsibility split** — Split packages by coherent responsibility, not by arbitrary document size.
- **Index/source agreement** — Keep terse indexes and expanded source documents synchronized.

### Composition

- **Extension dependency** — Extend broader conventions through explicit dependencies.
- **Reference dependency** — Refer to externally owned rules instead of copying them.
- **No duplication** — Reject duplicated ownership and copied inherited content.

### Validation

- **Scaffold validation** — Validate records, layout, guides, README, knowledge, manifests, licenses, and references together.
- **Policy separation** — Leave deterministic enforcement to the policy-owning tool or repository.
- **Missing-policy request** — Request an authoritative example when a required policy is absent.
