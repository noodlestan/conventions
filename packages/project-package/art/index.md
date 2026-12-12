# Conventions: Project Package

## Conventions: Project Package / Project Context

:READ `./src/project-context.md` for expanded rules and examples.

- **Project Owner** – Identify the owning project in the package record with an explicit `Owner: Project: {name}` field.
- **Project Path** – Record the package path relative to the owning project in the package record's `Path` field.
- **Lifecycle Metadata** – Record whether the project package is published and private in the package record.
- **Planning Ownership** – State whether package work is planned in the project backlog or a package-local backlog.
- **Behavior Boundary** – Leave application and library behavior rules to their owning packages; keep only project context here.

## Conventions: Project Package / Scaffold

:READ `./src/scaffold.md` for expanded rules and examples.

- **Project Package Root Resources** – Keep the package's record, guide, README, license, and knowledge core at its recorded `Path`.
- **Project Package Templates** – Start project-package guides and READMEs from this package's templates, replacing placeholders with the package's project context.

## Conventions: Project Package / Guide

:READ `./src/guide.md` for expanded rules and examples.

- **Project Owner in Guide** – Name the owning project in the package guide's Records Management section.

## Conventions: Project Package / README

:READ `./src/readme.md` for expanded rules and examples.

- **Project Link** – Link the owning project from the package README introduction.
