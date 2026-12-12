# Conventions: NPM Manifest

## Conventions: NPM Manifest / Record-Derived Fields

:READ `./src/record-derived-fields.md` for expanded rules and examples.

- **Root Identity** – Use the repository record's `Canonical` value as the root manifest's `name`.
- **Root Description** – Copy the repository record's `Description` verbatim into the root manifest's `description`.
- **Package Identity** – Copy the package record's `Canonical Name` and `Path` into the manifest's `name` and `repository.directory`.
- **Package Description** – Copy the package record's `Description` verbatim into the package manifest's `description`.
- **Published Files** – Copy the package record's `Files` list verbatim into the manifest's `files` array.

## Conventions: NPM Manifest / Manifest Fields

:READ `./src/manifest-fields.md` for expanded rules and examples.

- **Root Versus Package Fields** – Place root-only fields in the workspace-root manifest and package-only fields in package manifests.
- **Canonical Field Order** – Order manifest keys according to `$OPS/knowledge/design/npm-manifests.md`.
- **Dependency Declaration and Pinning** – Declare each dependency in the kind required by Ops, with exact versions for `dependencies` and `devDependencies` and caret ranges for `peerDependencies`.
- **Required Published Files** – Include `README.md`, `LICENSE-MIT`, and `CHANGELOG.md` in every public package's `files` array.
- **Compatibility Fields** – Declare runtime constraints in `engines` and framework requirements in `peerDependencies`.
