# Guide: {{Repository Name from _records/repository.art}}

> {{Purpose from _records/repository.art}}

{{Description from _records/repository.art}}

## Recommended Reading

Agents SHOULD scan these files for definitions and resource locations when faced with uncertainty or ambiguity that may result from missing resources.

- `_guide.md` — this file: repository overview, layout, setup, verification.
- `_records/repository.art` — the repository record.
- `_records/project.art` — the project record, when present.

<!-- Adapt: keep the core entries; add only indexes and records an agent needs to resolve ambiguity. -->

## Repository Layout

```
_guide.md      — this file
_records/      — repository and project records
knowledge/     — repository knowledge
{{directory}}  — {{what it holds}}
```

<!-- Adapt: show the actual repository tree in the code block. Describe only non-obvious locations. -->

## Records Management

Records are co-located with the resources they describe in `_records/` directories:

- **Repository:** `_records/repository.art`
- **Project:** `_records/project.art` (when present)
- **Package:** `{{package path}}/_records/package.art`

<!-- Adapt: list only the records the repository actually owns. -->

## Knowledge References

This repository maintains knowledge references at:

- `knowledge/index.md` — Repository-level knowledge.
- {{knowledge index path}} — {{what it covers}}

<!-- Adapt: list repository and package knowledge entry points that exist. -->

## Conventions

This repository follows strict conventions.

Read the convention indexes listed below and follow them when planning and executing work.

- `./node_modules/{{convention package}}/art/index.md` — {{what it covers}}

<!-- Adapt: list adopted convention indexes; follow their links instead of copying their rules. -->

## Operating Instructions

### Operating Instructions: Setting Up

**Instructions:**

Run from the repository root:

```bash
npm ci
```

### Operating Instructions: Verifying Step

{{focused verification command and working directory}}

### Operating Instructions: Verifying Completion

Run from the repository root:

```bash
npm run ci
```

<!-- Adapt: commands come from the root package.json. State where each must be run; omit levels the repository does not have. -->
