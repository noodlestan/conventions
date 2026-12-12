# Conventions: Repository

## Conventions: Repository / Root Records

:READ `./src/root-records.md` for expanded rules and examples.

- **Root Repository Record** – Place the repository record at `_records/repository.art` at the repository root.
- **Repository Record Metadata** – Record applicable repository identity, ownership, privacy, workspace, toolchain, and package-file metadata.

## Conventions: Repository / Scaffold

:READ `./src/scaffold.md` for expanded rules and examples.

- **Root Guide Location** – Place the repository guide at `_guide.md`.
- **Root README Location** – Place the repository README at `README.md`.
- **Root License Location** – Place `LICENSE-MIT` at the repository root.
- **Root Knowledge Location** – Place repository-owned knowledge under `knowledge/`.
- **Repository Templates** – Start repository guides and READMEs from this package's templates, adapting their placeholders to the repository record.

## Conventions: Repository / Root Alignment

:READ `./src/root-alignment.md` for expanded rules and examples.

- **Root Resource Alignment** – Keep root records, the root manifest when present, and declared root resources mutually consistent.

## Conventions: Repository / Guide

:READ `./src/guide.md` for expanded rules and examples.

- **Guide Heading** – Use `# Guide: {Name}` for a repository guide.
- **Record-Derived Identity** – Copy the governed record's identity and purpose text into the guide without inventing a competing purpose.
- **Recommended Reading** – Start the guide's navigation with a `Recommended Reading` section that points to the guide, governing records, and relevant local references.
- **Resource Layout** – Show a concise layout that names only resources governed by the guide and explains each location's role.
- **Convention References** – Link adopted convention indexes and defer their detailed rules instead of copying them into the guide.
- **Setup Instructions** – State the canonical setup command and where it must be run.
- **Verification Instructions** – Distinguish focused step verification from completion-level validation and state the command for each applicable level.

## Conventions: Repository / README

:READ `./src/readme.md` for expanded rules and examples.

- **README Heading** – Use the governed resource's canonical public name as the README heading.
- **Record-Derived Introduction** – Copy the applicable record's `Purpose` and `Description` into the README introduction.
- **Contents Summary** – List the governed resource's discoverable packages, applications, or entry points when it contains multiple units.
- **Authoritative Links** – Link deeper documentation and related resources to their authoritative locations.
- **Development Commands** – Document the commands contributors use to develop and verify the governed resource.
- **License Presentation** – Present the applicable license and copyright with a link to the license text.
