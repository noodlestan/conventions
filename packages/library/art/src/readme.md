# Conventions: Library / README

**Purpose:** Make a library's adoption path visible from its README.

**Description:** Guidance for the installation and first-reading steps a consumer needs.

## Convention: Adoption Entry Point

**Summary:** Show the first command or reading step a consumer needs to adopt the resource.

**Avoid:**

```md
## Usage

See the documentation.
```

**Prefer:**

````md
## Installation

```bash
npm install @scope/library
```

## Usage

Read `art/index.md` first.
````

## Convention: Library Templates

**Summary:** Start library guides and READMEs from this package's templates, adapting their placeholders to the library's record.

**Prefer:**

```text
README.md  — templates/README.md, filled from _records/package.art
_guide.md  — templates/_guide.md, filled from the same record and the library layout
```
