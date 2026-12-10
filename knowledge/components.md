# Components: Conventions

**Purpose:** Explain the knowledge components that govern convention authoring, scaffolding, and validation.

## Summary

The conventions ecosystem has four cooperating layers: convention packages, repository and project structure, knowledge resources, and operational policies. Packages own reusable rules; knowledge explains their architecture; policies define deterministic validity; guides and records locate and identify the resources.

## Knowledge Components

### Overview

`overview.md` gives the terse orientation, purpose, benefits, definitions, and use cases. It explains why normalization and validation matter without duplicating individual convention catalogs.

### Principles

`principles.md` states the durable design constraints: consistency, strictness, inheritance, refinement, normalization, explicit validation, and no silent lifecycle actions.

### Authoring

`authoring.md` explains how to write, split, index, depend on, scaffold, and release convention content. It owns writing mechanics; package-specific rules remain in convention packages.

### Design

`design/` holds focused architecture documents that need more detail than the overview or principles. Dependency and ownership semantics belong in `design/dependencies.md`.

### Decision Records

`records/adr/` holds adopted architectural decisions and their consequences. The taxonomy and packaging records constrain ownership and distribution without enumerating every convention package.

## Validation Surface

Reviewers validate the package's guide, records, manifest, knowledge entry points, convention index, source references, dependency declarations, and release files as one scaffold. A valid iteration preserves ownership and dependency direction instead of merely adding files.
