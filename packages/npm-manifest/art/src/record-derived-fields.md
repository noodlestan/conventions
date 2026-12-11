# Conventions: NPM Manifest / Record-Derived Fields

**Purpose:** Keep root and package manifest identity and descriptions reproducible from the authoritative record.

**Description:** Rules for copying repository and package record identity and description fields into manifest fields.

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
