# Conventions: Guide / Navigation

**Purpose:** Let readers find the resources and conventions needed to work safely.

**Description:** Recommended reading, governed resource layout, records, knowledge references, and adopted convention links.

## Convention: Recommended Reading

**Summary:** Start the guide's navigation with a `Recommended Reading` section that points to the guide, governing records, and relevant local references.

**Avoid:**

```md
## Recommended Reading

- `README.md`
```

**Prefer:**

```md
## Recommended Reading

- `_guide.md` — this file: system overview, layout, setup, verification.
- `_records/project.art` — the project record.
```

## Convention: Resource Layout

**Summary:** Show a concise layout that names only resources governed by the guide and explains each location's role.

**Avoid:**

```md
## Repository Layout

Everything is somewhere under the repository root.
```

**Prefer:**

```md
## Repository Layout

_guide.md — this file
_records/ — project and repository records
knowledge/ — repository knowledge
```

## Convention: Convention References

**Summary:** Link adopted convention indexes and defer their detailed rules instead of copying them into the guide.

**Avoid:**

```md
## Conventions

TypeScript uses strict types, explicit return types, and ...
```

**Prefer:**

```md
## Conventions

::READ `./node_modules/@noodlestan/conventions-typescript/art/index.md`
```
