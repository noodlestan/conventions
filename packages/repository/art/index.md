# Conventions: Repository

**Purpose:** Keep a repository's root scaffold, records, and resource relationships explicit and aligned.

**Description:** Rules for root repository records, optional project relationships, root resource locations, and cross-resource alignment. Document-specific content belongs to referenced convention packages.

## Principles

- Give the repository root one explicit record.
- Keep optional project relationships visible without forcing them.
- Put root resources in repeated, discoverable locations.
- Reference content conventions instead of copying them.

## Conventions: Repository / Root Records

:READ `./src/root-records.md` for expanded rules and examples.

- **Root Repository Record** – Place the repository record at `_records/repository.art`.
- **Repository Record Metadata** – Record applicable repository identity, ownership, privacy, workspace, toolchain, and package-file metadata.
- **Optional Project Relationship** – Record a project relationship only when the repository has a distinct project resource.

## Conventions: Repository / Root Scaffold

:READ `./src/root-scaffold.md` for expanded rules and examples.

- **Root Guide Location** – Place the repository guide at `_guide.md`.
- **Root README Location** – Place the repository README at `README.md`.
- **Root License Location** – Place the repository license at the root.
- **Root Planning Locations** – Place repository-owned roadmap and backlog resources under `_roadmap/` and `_backlog/`.
- **Root Knowledge Location** – Place repository-owned knowledge under `knowledge/`.

## Conventions: Repository / Root Alignment

:READ `./src/root-alignment.md` for expanded rules and examples.

- **Root Resource Alignment** – Keep root records and declared root resources mutually consistent.
- **Adopted Convention References** – Reference adopted convention packages from the root guide.
