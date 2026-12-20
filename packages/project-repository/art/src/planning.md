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

**Summary:** Name the repository where the project is hosted in `Repository`. There is no `Planning` field; planning location is expressed by record placement, `Management`, and `artDependencies`.

**Prefer:**

```md
**Repository:** Repository: Art MD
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

## Convention: Planning Package artDependencies

**Summary:** Declare each planning package's implementation counterpart in that package manifest's `artDependencies` field, ordered after `publishConfig` per `$OPS/knowledge/design/npm-manifests.md`.

**Required:**

```json
{
  "name": "stickfoo-project-metro-apps-one",
  "private": true,
  "artDependencies": [
    {
      "type": "implementation",
      "package": "@stickfoo/metro-one",
      "url": "https://github.com/noodlestan/stickfoo-metro.git",
      "directory": "apps/one",
      "roles": ["primary"]
    }
  ]
}
```

Use the settled form from `$OPS/knowledge/design/art-dependencies.md`: every entry carries `type: "implementation"` and names the implementation package by its canonical npm name in `package` (never by repository slug), a mandatory `url`, a mandatory `directory` (the target's path inside the implementation repository), and `roles: ["primary"]`. The implementation counterpart declares the planning package with `type: "planning"`; reciprocity is advisory (DECIDED) and missing reciprocity never blocks.
