# Conventions: Project Repository

**Purpose:** Make a project's repository home and its project-level boundaries explicit and resolvable.

**Description:** Rules for the project record, the project/repository relationship, root resource integration, and project-level planning boundaries. Repository scaffold, package, guide, license, manifest, application, library, and project-package content rules remain owned by referenced packages.

## Principles

- A project repository is the implementation or planning home of one project.
- The project record owns project identity; the repository record owns repository identity.
- Ownership is recorded on both sides of the project/repository relationship.
- Root project and repository records are integrated through the repository guide.
- Planning scope is stated at the project level; child owners keep their own planning artefacts.
- Generic repository, package, guide, license, manifest, application, library, and project-package rules remain owned by referenced packages.

## Conventions: Project Repository / Project Record

:READ `./src/project-record.md` for expanded rules and examples.

- **Project Record Location** – Place the project record at `_records/project.art` in the repository that hosts the project.
- **Project Record Metadata** – Record the project's purpose, description, owner, keywords, privacy, and license as applicable.

## Conventions: Project Repository / Repository Relationship

:READ `./src/repository-relationship.md` for expanded rules and examples.

- **Implementation Home** – Name the project's implementation repository in the project record's `Repository` field.
- **Planning Home** – Name the planning repository in `Planning` when project planning is coordinated away from implementation packages.
- **Repository Hosted Project** – Record the project hosted by the repository as the repository record's `Owner`.

## Conventions: Project Repository / Project Resources

:READ `./src/project-resources.md` for expanded rules and examples.

- **Project Resources** – List owned packages, applications, and child projects in the project record's `Resources` field.
- **Root Record Integration** – Name both the project and repository records in the root guide's record list.

## Conventions: Project Repository / Planning Boundaries

:READ `./src/planning-boundaries.md` for expanded rules and examples.

- **Project Planning Scope** – State the project's planning workflows and scope in the project record's `Management` field.
- **Project Parking Lots** – Place project roadmap and backlog parking lots at `_roadmap/_parking-lot.md` and `_backlog/_parking-lot.md`.
- **Child Planning Ownership** – State when packages or applications own their own planning artefacts instead of the project-wide backlog.
