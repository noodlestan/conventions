# Convention Package: README

**Status:** Scaffold only.

**Purpose:** Define public README structure for repositories, packages, and applications.

**Dependencies:** Extends `@noodlestan/conventions-package`; consumes repository, project, and package record conventions.

## Groups

### Content

- **README identity** — Name the resource and state its purpose in a concise introduction.
- **Adoption and links** — Provide installation, usage, entry points, contents, and authoritative deeper links appropriate to the resource.
- **Development and license** — Document relevant development commands and identify the applicable license.

### Record sources

- **Project README source** — Copy project `Purpose` into the tagline and project `Description` into the introductory body.
- **Package README source** — Copy package `Purpose` and `Description` into the package introduction.
- **Identity source** — Copy the record's canonical name or public name into the README title.
