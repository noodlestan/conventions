# Conventions: Package / Scaffold

**Purpose:** Give every concrete package a small, discoverable baseline without prescribing package-manager-specific files.

**Description:** Required package-root resources, the mandatory knowledge core, and use of the package-local guide and README templates. Package-type and package-manager additions belong to their respective conventions.

## Convention: Package Root Resources

**Summary:** Keep the package record, guide, README, CHANGELOG.md, LICENSE-MIT, and knowledge directory at their canonical package paths.

**Avoid:**

```text
packages/parser/
  README.md
  docs/package-record.md
  package.json
```

**Prefer:**

```text
packages/parser/
  _records/package.art
  _guide.md
  README.md
  CHANGELOG.md
  LICENSE-MIT
  knowledge/
  {package-manager manifest}
```

Create deployment records and other manager-specific files according to the selected package-manager conventions.

## Convention: Mandatory Knowledge Core

**Summary:** Include `knowledge/index.md` and `knowledge/overview.md` in every concrete package; other knowledge documents are optional.

**Avoid:**

```text
knowledge/
  overview.md
```

**Prefer:**

```text
knowledge/
  index.md
  overview.md
```

## Convention: Package Guide and README Templates

**Summary:** Start package guides and READMEs from this package's templates, replacing their placeholders with package-specific content.

**Required:**

```md
> Parse Art modules for library and application consumers.

Conventions for parsing Art syntax and producing structured documents.
```

Apply any additional guide or README rules owned by the package's specific type.
