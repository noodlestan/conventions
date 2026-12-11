# Conventions: Project Package

**Purpose:** Keep project-owned packages traceable to their project while preserving separate package-type behavior.

**Description:** Project-package rules for ownership and relationships, package location and integration, lifecycle and planning metadata, and the boundary between project context and application or library policy.

## Principles

- A project package is a resource of its owning project, not an independently owned package.
- Project and repository relationships are recorded where authoritative project records can resolve them.
- Location and lifecycle metadata make package integration and maintenance observable.
- Application and library conventions describe behavior; project-package conventions describe ownership context.
- Generic package, repository, guide, README, license, manifest, application, and library rules remain owned by referenced packages.

## Conventions: Project Package / Ownership

:READ `./src/ownership.md` for expanded rules and examples.

- **Project Owner** – Identify the owning project in the package record.
- **Project Relationship** – Record the repository or namespace relationship when the owning project defines one.

## Conventions: Project Package / Location

:READ `./src/location.md` for expanded rules and examples.

- **Project Package Path** – Record the package path relative to the owning project or repository.
- **Project Integration** – Keep the package guide and record reachable from the owning project resources.

## Conventions: Project Package / Lifecycle

:READ `./src/lifecycle.md` for expanded rules and examples.

- **Lifecycle Metadata** – Record publication and privacy state for the project package.
- **Planning Ownership** – State whether package planning belongs to the project or package-local planning resources.

## Conventions: Project Package / Behavior

:READ `./src/behavior.md` for expanded rules and examples.

- **Behavior Composition** – Apply application or library conventions according to package behavior, not project ownership.
