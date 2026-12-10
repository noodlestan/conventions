# Convention Package: Package

**Status:** Scaffold only.

**Purpose:** Define the concrete package scaffold and package record; this is the package convention extended by repositories, applications, libraries, and project packages.

**Dependencies:** Extends `@noodlestan/conventions-abstract-package`. Guide, README, license, knowledge, and NPM manifest conventions consume this package's record rules; this package does not own their content.

## Groups

### Package record

- **Package record creation** — Create `{package}/_records/package.art` for every concrete package.
- **Package name** — Record the package name and canonical name in the package record.
- **Package purpose** — Record `Purpose` and `Description` as authoritative package-record fields.

## Examples

See `examples.md`.
