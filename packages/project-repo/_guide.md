# Conventions: Project Repository

Project-repository conventions for identifying a repository as a project's implementation or planning home, recording ownership and relationship, integrating root records, and setting project-level planning boundaries.

## Recommended Reading

Agents SHOULD scan these files when creating or maintaining a project repository:

- `art/index.md` — the project-repository rule index.
- `art/src/project-record.md` — project record location and metadata.
- `art/src/repository-relationship.md` — implementation and planning homes, hosted project.
- `art/src/project-resources.md` — project resources and root record integration.
- `art/src/planning-boundaries.md` — planning scope, parking lots, child ownership.
- `_records/package.art` — package identity and dependency semantics.
- `_records/npm-deployment.art` — publication record.

## Package Layout

```
_guide.md                    — package overview and layout
_records/                    — package and deployment records
art/index.md                 — terse convention index
art/src/{group}.md           — expanded convention groups
README.md                    — consumer installation and usage
CHANGELOG.md                 — released versions
LICENSE-MIT                  — package license
package.json                 — package metadata
```

## Dependencies

This package extends repository conventions and references knowledge, conventions, package, project-package, guide, license, NPM manifest, application, and library conventions. Those packages retain ownership of repository scaffold, knowledge, package identity and behavior, guide content, license format, manifest fields, and meta-validation. This package adds only project-repository ownership, relationship, integration, and planning-boundary rules.

## Records Management

- **Package:** `_records/package.art`
- **Deployment:** `_records/npm-deployment.art`
- **Project:** `{repository}/_records/project.art`
- **Repository:** `{repository}/_records/repository.art`

## Operating Instructions: Verification

Run from this package directory:

```bash
npm run ci
```
