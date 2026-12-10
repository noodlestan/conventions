# Convention Package: NPM Manifest

**Status:** Scaffold only.

**Purpose:** Define only the NPM manifest rules needed when scaffolding repositories and packages.

**Dependencies:** Extends `@noodlestan/conventions-package`; references the applicable Ops manifest policies. It is the only requested package that assumes NPM.

## Groups

### Record-derived fields

- **Package description source** — Copy package-record `Description` verbatim into a package manifest's `description`.
- **Package identity source** — Copy package-record `Canonical Name` and `Path` into package identity and repository location fields.
- **Root description source** — Copy root repository-record `Description` verbatim into the root manifest's `description`.

### Scaffold fields

- **Root/package distinction** — Apply root-only fields and package-only fields at the correct level.
- **Field order** — Follow the canonical field order from Ops policy.
- **Dependency declaration** — Use the dependency kind and pinning policy defined by Ops.
- **Published files** — Include required public-package documentation and license files.

## Examples

See `examples.md` for authoritative manifest examples and policy sources.
