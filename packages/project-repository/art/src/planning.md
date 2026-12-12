# Conventions: Project Repository / Planning

> Extends and overrides `@noodlestan/conventions-repository`.

**Purpose:** Make project ownership, composition, and planning homes explicit in the project record.

**Description:** Guidance for project record fields and parking-lot locations that specialize the repository conventions.

## Convention: Project Resources

**Summary:** List the project's owned packages, applications, and child projects in its `Resources` field.

**Prefer:**

```md
**Resources:**

- Package: Parser
- Package: Serializer
- Package: Constructs
```

## Convention: Project Homes

**Summary:** Name the implementation repository in `Repository` and the planning repository in `Planning` when planning is separate.

**Prefer:**

```md
**Repository:** Repository: Stickfoo Project
**Planning:** Repository: Stickfoo Project
```

## Convention: Project Planning Scope

**Summary:** State the project's planning workflows and per-package planning ownership in `Management`.

**Avoid:**

```md
**Management:** Uses planning workflows.
```

**Prefer:**

```md
**Management:** Uses Workflow: Planning Work with one backlog per package, coordinating with Workflow: Roadmapping from one project-wide roadmap.
```

## Convention: Project Parking Lots

**Summary:** Place project roadmap and backlog parking lots at `_roadmap/_parking-lot.md` and `_backlog/_parking-lot.md`.

**Prefer:**

```text
_roadmap/_parking-lot.md
_backlog/_parking-lot.md
```

## Convention: Repository Hosted Project

**Summary:** Record the project hosted by the repository as the repository record's `Owner`.

**Avoid:**

```md
**Owner:** Noodlestan Collective
```

**Prefer:**

```md
**Owner:** Project: Art MD
```
