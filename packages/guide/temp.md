# Convention Package: Guide

**Status:** Scaffold only.

**Purpose:** Define guide headings and the minimum operational content for repositories, projects, and packages.

**Dependencies:** Extends `@noodlestan/conventions-package`; consumes repository, project, and package record conventions.

## Groups

### Structure

- **Guide identity** — Identify the governed resource and copy its record-derived identity and purpose fields verbatim.
- **Guide navigation** — Include recommended reading, layout, records, knowledge, and convention references appropriate to the governed resource.

### Operations

- **Workflow references** — Identify applicable planning, delegation, execution, and deployment workflows.
- **Setup and verification** — State canonical setup, focused verification, and completion-level validation commands.

### Record sources

- **Repository guide source** — Copy repository `Purpose` and `Description` into the root guide's purpose text.
- **Package guide source** — Copy package `Purpose` into the package guide's identity text; include `Description` only where the guide format has a matching field.
