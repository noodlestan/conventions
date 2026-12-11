# Conventions: Application

**Purpose:** Keep executable applications identifiable, private, runnable, and bounded.

**Description:** Application-only rules for package identity and purpose, unpublished manifest posture, runtime and tooling fields, and boundaries between application code, assets, deployment resources, and workspace tooling.

## Principles

- An application record states the user-facing or operational outcome.
- Applications are private workspaces unless a separate publication policy says otherwise.
- Runtime and tooling fields describe what the application actually runs.
- Application dependencies do not silently become workspace or planning dependencies.
- Generic package, guide, README, license, knowledge, and manifest rules remain owned by referenced packages.

## Conventions: Application / Identity

:READ `./src/identity.md` for expanded rules and examples.

- **Application Identity** – Identify the package as an application and state its user-facing or operational outcome.
- **Application Deployment Record** – Record deployment resources when the application is deployable.

## Conventions: Application / Runtime

:READ `./src/runtime.md` for expanded rules and examples.

- **Runtime Entry** – Declare the executable entry and runtime module fields that the application uses.
- **Runtime Requirements** – Record the Node and package-manager requirements when the application depends on them.
- **Tooling Fields** – Keep application formatter, bundler, and build-tool configuration in the manifest or its referenced config.
- **Application Commands** – Document development, build, preview, test, and completion commands that exist.

## Conventions: Application / Boundaries

:READ `./src/boundaries.md` for expanded rules and examples.

- **Private Manifest Posture** – Mark an application private and unpublished.
- **Application Boundary** – Keep application source, assets, configuration, and deployment resources distinct.
- **Dependency Boundary** – Keep runtime dependencies separate from tooling and external planning metadata.
