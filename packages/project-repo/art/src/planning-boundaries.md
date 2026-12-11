# Conventions: Project Repository / Planning Boundaries

**Purpose:** Make the project's planning scope explicit without duplicating root repository layout rules.

**Description:** These rules state project-level planning metadata and project parking-lot locations. Root roadmap and backlog locations and guide workflow content remain owned by repository and guide conventions.

## Convention: Project Planning Scope

**Summary:** State the project's planning workflows and scope in the project record's `Management` field.

**Avoid:**

```md
**Management:** Uses planning workflows.
```

**Prefer:**

```md
**Management:** Uses Workflow: Roadmapping and Workflow: Planning Work.
```

## Convention: Project Parking Lots

**Summary:** Place project roadmap and backlog parking lots at `_roadmap/_parking-lot.md` and `_backlog/_parking-lot.md`.

**Avoid:**

```text
planning/parking-lot.md
```

**Prefer:**

```text
_roadmap/_parking-lot.md
_backlog/_parking-lot.md
```

## Convention: Child Planning Ownership

**Summary:** State in the project record's `Management` field when packages or applications own their own planning artefacts instead of the project-wide backlog.

**Avoid:**

```md
**Management:** Uses Workflow: Planning Work from one project-wide backlog.
```

**Prefer:**

```md
**Management:** Uses Workflow: Planning Work with one backlog per package, coordinating with Workflow: Roadmapping from one project-wide roadmap.
```
