# Conventions: Repository / Scaffold

**Purpose:** Give a repository a discoverable root scaffold for records and resources.

**Description:** Required repository-root locations for the guide, README, license, and knowledge. Document-specific content remains owned by this package's other groups or the applicable package-manager conventions.

## Convention: Root Guide Location

**Summary:** Place the repository guide at `_guide.md`.

**Avoid:**

```text
docs/guide.md
```

**Prefer:**

```text
_guide.md
```

## Convention: Root README Location

**Summary:** Place the repository README at `README.md`.

**Avoid:**

```text
docs/README.md
```

**Prefer:**

```text
README.md
```

## Convention: Root License Location

**Summary:** Place `LICENSE-MIT` at the repository root.

**Avoid:**

```text
legal/LICENSE-MIT
```

**Prefer:**

```text
LICENSE-MIT
```

## Convention: Root Knowledge Location

**Summary:** Place repository-owned knowledge under `knowledge/`.

**Avoid:**

```text
docs/knowledge/
```

**Prefer:**

```text
knowledge/
```

## Convention: Repository Templates

**Summary:** Start repository guides and READMEs from this package's templates, adapting their placeholders to the repository record.

**Prefer:**

```text
README.md  — templates/README.md, filled from _records/repository.art
_guide.md  — templates/_guide.md, filled from the same record and the repository layout
```
