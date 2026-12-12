# Conventions: Project Package / Scaffold

> Extends and overrides `@noodlestan/conventions-package`.

**Purpose:** Keep a project-owned package's scaffold discoverable at its recorded path.

**Description:** Guidance for the package-root resources and the project-package templates.

## Convention: Project Package Root Resources

**Summary:** Keep the package's record, guide, README, license, and knowledge core at its recorded `Path`.

**Avoid:**

```text
project/
  package-record.art
  docs/README.md
  package.json
```

**Prefer:**

```text
libs/parser/
  _records/package.art
  _guide.md
  README.md
  LICENSE-MIT
  knowledge/
    index.md
    overview.md
  {package-manager manifest}
```

## Convention: Project Package Templates

**Summary:** Start project-package guides and READMEs from this package's templates, replacing placeholders with the package's project context.

**Prefer:**

```text
README.md  — templates/README.md, filled from _records/package.art
_guide.md  — templates/_guide.md, filled from the same record and the project context
```
