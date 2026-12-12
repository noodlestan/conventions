# {{Package Name from _records/package.art}}

{{one-line description from _records/package.art}}

## Recommended Reading

Agents SHOULD scan these files for definitions and resource locations when faced with uncertainty or ambiguity that may result from missing resources.

- `_guide.md` — this file: package overview, layout, and operating instructions.
- `README.md` — package readme.
- `knowledge/index.md` — package knowledge reference.

<!-- Adapt: keep the core entries; add only indexes and records an agent needs to resolve ambiguity. -->

## Package Layout

```
_records/ — package and deployment records
{{directory}} — {{what it holds}}
```

<!-- Adapt: show the actual package tree in the code block. Describe only non-obvious locations. -->

## Records Management

- **Owner:** the project named by the package record
- **Package:** `_records/package.art`
- **Deployment:** {{deployment record from package-manager conventions}}

<!-- Provenance: the owner and package paths come from the package record. Adapt: the deployment record type comes from the governing package-manager conventions. -->

## Knowledge References

This package maintains a knowledge reference at `knowledge/index.md`:

- {{document}} — {{purpose}}

<!-- Adapt: list the actual knowledge documents. Omit the section when the package has none. -->

## Conventions

This package follows strict conventions.

::READ `{{governing guide}}` for repository-wide conventions.

<!-- Adapt: point at the governing conventions entry point; do not copy its rules here. -->

## Operating Instructions

### Operating Instructions: Setting Up

{{setup command and working directory}}

### Operating Instructions: Verifying Step

{{focused verification command and working directory}}

### Operating Instructions: Verifying Completion

{{completion-level verification command}}

<!-- Adapt: command names come from package.json scripts. State where each must be run; omit steps the package does not have. -->
