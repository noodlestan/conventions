# Conventions: Package

## Conventions: Package / Package Records

:READ `./src/package-records.md` for expanded rules and examples.

- **Package Record Presence** – Create `{package}/_records/package.art` as the concrete package's identity record.
- **Package Identity** – Record the canonical name; derive the package name from the text after the record kind heading.
- **Authoritative Purpose** – Keep the package's authoritative `Purpose` and `Description` fields in its package record.

## Conventions: Package / Scaffold

:READ `./src/scaffold.md` for expanded rules and examples.

- **Package Root Resources** – Keep the package record, guide, README, CHANGELOG.md, LICENSE-MIT, and knowledge directory at their canonical package paths.
- **Mandatory Knowledge Core** – Include `knowledge/index.md` and `knowledge/overview.md` in every concrete package; other knowledge documents are optional.
- **Package Guide and README Templates** – Start package guides and READMEs from this package's templates, replacing their placeholders with package-specific content.

## Conventions: Package / Guide

:READ `./src/guide.md` for expanded rules and examples.

- **Guide Heading** – Use `# Guide: {Name}` for a repository or project guide, and use the governed package name when a package guide follows the package's established identity heading.
- **Record-Derived Identity** – Copy the governed record's identity and purpose text into the guide without inventing a competing purpose.
- **Recommended Reading** – Start the guide's navigation with a `Recommended Reading` section that points to the guide, governing records, and relevant local references.
- **Resource Layout** – Show a concise layout that names only resources governed by the guide and explains each location's role.
- **Convention References** – Link adopted convention indexes and defer their detailed rules instead of copying them into the guide.
- **Workflow References** – List each applicable workflow with its canonical path and the outcome it organizes.
- **Setup Instructions** – State the canonical setup command and where it must be run.
- **Verification Instructions** – Distinguish focused step verification from completion-level validation and state the command for each applicable level.

## Conventions: Package / README

:READ `./src/readme.md` for expanded rules and examples.

- **README Heading** – Use the governed resource's canonical public name as the README heading.
- **Record-Derived Introduction** – Copy the applicable record's `Purpose` and `Description` into the README introduction.
- **Contents Summary** – List the governed resource's discoverable packages, applications, or entry points when it contains multiple units.
- **Authoritative Links** – Link deeper documentation and related resources to their authoritative locations.
- **Development Commands** – Document the commands contributors use to develop and verify the governed resource.
- **License Presentation** – Present the applicable license and copyright with a link to the license text.
