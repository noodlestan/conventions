# Convention Package: Repository

**Status:** Scaffold only.

**Purpose:** Define the root repository scaffold, extending concrete package conventions without assuming a technology stack.

**Dependencies:** Extends `@noodlestan/conventions-package`; directly depends on `@noodlestan/conventions` for meta-validation.

## Groups

### Root records

- **Repository record** — Create `_records/repository.art` at the repository root.
- **Repository record fields** — Record repository purpose, description, canonical identity, owner, privacy, workspaces, language, toolchain, and package-file metadata as applicable.

### Root scaffold

- **Root guide** — Create `_guide.md` at the repository root.
- **Root README** — Create `README.md` at the repository root.
- **Root license** — Create the repository license file at the root.
- **Root planning and knowledge** — Create `_roadmap/`, `_backlog/`, and `knowledge/` when the repository owns those resources.

### Validation

- **Root resource alignment** — Keep root records, guide, README, manifest, license, planning directories, and knowledge index mutually consistent.
- **Convention references** — Reference adopted convention packages from the guide instead of copying their rules.

## Examples

See `examples.md`.
