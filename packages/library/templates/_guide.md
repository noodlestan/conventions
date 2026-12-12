# {{Library Name from _records/package.art}}

{{one-line description from _records/package.art}}

## Recommended Reading

Agents SHOULD scan these files for definitions and resource locations when faced with uncertainty or ambiguity that may result from missing resources.

- `_guide.md` — this file: library overview, layout, and operating instructions.
- `README.md` — library readme.
- `knowledge/index.md` — library knowledge reference.

<!-- Adapt: keep the core entries; add only indexes and records an agent needs to resolve ambiguity, prioritizing the public boundary. -->

## Package Layout

```
_records/ — package and deployment records
{{directory}} — {{what it holds}}
```

<!-- Adapt: show the actual library tree. Keep src, test and build locations explicit; describe only non-obvious directories. -->

## Records Management

Records are co-located with the resources they describe in `_records/` directories:

- **Package:** `_records/package.art`
- **Deployment:** {{deployment record from package-manager conventions}}

## Knowledge References

This library maintains a knowledge reference at `knowledge/index.md`:

- {{document}} — {{purpose}}

<!-- Adapt: list the actual knowledge documents. Omit the section when the library has none. -->

## Conventions

This library follows strict conventions.

::READ `{{governing guide}}` for repository-wide conventions.

<!-- Adapt: point at the governing conventions entry point; do not copy its rules here. -->

## Operating Instructions

### Operating Instructions: Setting Up

{{setup command and working directory}}

### Operating Instructions: Verifying Step

{{focused verification command and working directory}}

### Operating Instructions: Verifying Completion

{{completion-level verification command}}

<!-- Adapt: command names come from package.json scripts. State where each must be run; omit steps the library does not have. -->
