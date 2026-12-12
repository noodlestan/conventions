# Conventions: NPM Manifest / Record-Derived Fields

**Purpose:** Make manifest identity, descriptions, and published files traceable to their authoritative records.

**Description:** Guidance for identity, description, and file fields derived from repository and package records.

## Convention: Root Identity

**Summary:** Use the repository record's `Canonical` value as the root manifest's `name`.

**Avoid:**

```json
{
  "name": "art-md"
}
```

**Prefer:**

```json
{
  "name": "noodlestan/art-md"
}
```

## Convention: Root Description

**Summary:** Copy the repository record's `Description` verbatim into the root manifest's `description`.

**Avoid:**

```json
{
  "description": "The Art MD monorepo."
}
```

**Prefer:**

```json
{
  "description": "Monorepo containing the Art MD roadmap and backlogs, language spec, knowledge, and library source code."
}
```

## Convention: Package Identity

**Summary:** Copy the package record's `Canonical Name` and `Path` into the manifest's `name` and `repository.directory`.

**Avoid:**

```json
{
  "name": "parser",
  "repository": {
    "type": "git",
    "url": "https://github.com/noodlestan/art-md.git"
  }
}
```

**Prefer:**

```json
{
  "name": "@art-md/parser",
  "repository": {
    "type": "git",
    "url": "https://github.com/noodlestan/art-md.git",
    "directory": "libs/parser/"
  }
}
```

## Convention: Package Description

**Summary:** Copy the package record's `Description` verbatim into the package manifest's `description`.

**Avoid:**

```json
{
  "description": "The parser package."
}
```

**Prefer:**

```json
{
  "description": "Parses context files and art modules into structured representations."
}
```

## Convention: Published Files

**Summary:** Copy the package record's `Files` list verbatim into the manifest's `files` array.

**Avoid:**

```json
{
  "files": ["src", "test", "scripts", "dist"]
}
```

**Prefer:**

```text
record Files: art, README.md, LICENSE-MIT, CHANGELOG.md
manifest:     "files": ["art", "README.md", "LICENSE-MIT", "CHANGELOG.md"]
```
