# Conventions: NPM Manifest

**Purpose:** Produce NPM manifests whose identity, descriptions, fields, dependencies, and published files agree with authoritative records and Ops policy.

**Description:** NPM-only rules for root and package manifest identity, field placement, key order, dependency pinning, and published files. Record, guide, README, and license conventions retain ownership of their resources.

## Principles

- Derive manifest identity and descriptions from the applicable records.
- Keep root-only and package-only fields at their defined level.
- Follow Ops policy for key order and dependency pins.
- Publish the documentation and license files required by policy.
- Leave deterministic validation and drift reporting to Commons Peer.

## Conventions: NPM Manifest / Record-Derived Fields

:READ `./src/record-derived-fields.md` for expanded rules and examples.

- **Root Identity** – Use the repository record's `Canonical` value as the root manifest's `name`.
- **Root Description** – Copy the repository record's `Description` verbatim into the root manifest.
- **Package Identity** – Copy the package record's `Canonical Name` and `Path` into `name` and `repository.directory`.
- **Package Description** – Copy the package record's `Description` verbatim into the package manifest.

## Conventions: NPM Manifest / Manifest Fields

:READ `./src/manifest-fields.md` for expanded rules and examples.

- **Root Versus Package Fields** – Keep root-only fields at the workspace root and package-only fields in package manifests.
- **Canonical Field Order** – Order manifest keys according to the Ops manifest policy.
- **Dependency Declaration and Pinning** – Declare dependencies in the required kind with exact pins for runtime and development, caret ranges for peers.
- **Required Published Files** – Include `README.md`, `LICENSE-MIT`, and `CHANGELOG.md` in every public package's `files`.
