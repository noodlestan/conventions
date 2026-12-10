# Convention Package Scaffolds

This file is the package-level scaffold note. The package directories below are intentionally scaffold-only; each package's `temp.md` records its intended scope and dependency questions before convention content is authored.

Scaffolding records are explicit: repository roots create `_records/project.art` and `_records/repository.art`; concrete packages create `{package}/_records/package.art`. Their purpose and description fields are authoritative inputs to manifest, guide, and README scaffolding.

## Authoring examples

- `checkouts/art-md/knowledge/` demonstrates a knowledge index with overview, components, design documents, and ADRs.
- `checkouts/ops/knowledge/design/` demonstrates focused policy/design documents for manifests and dependency validation.
- `checkouts/registry/knowledge/` demonstrates a component/design/ADR index with explicit external policy references.
- `checkouts/art-js/knowledge/` demonstrates a compact architecture index with package references.
- `checkouts/art-works/knowledge/` demonstrates a minimal package-reference index.
- `checkouts/conventions/packages/typescript/` demonstrates the standard published package scaffold and indexed source documents.
- `checkouts/conventions/packages/solidjs/` demonstrates extension through a declared package dependency.
- `checkouts/conventions/packages/commits/` demonstrates a package that references externally owned convention content.
- `checkouts/art-md/libs/parser/` demonstrates a published library package with local knowledge.
- `checkouts/art-md/cli/bin/` demonstrates a CLI package with entry points, integration tests, and deployment records.
- `checkouts/art-md/spec/` demonstrates a content-only package with no dedicated knowledge.
- `checkouts/art-js/cli/bin/` demonstrates a package that uses repository-level conventions without local knowledge.
- `checkouts/no-comply/apps/standard-ui-demo/` demonstrates a private application package with deployment records.
- `checkouts/no-comply/libs/standard-ui/` demonstrates a published library with scripts, SCSS, source, and peer dependencies.
- `checkouts/purrception/libs/primitives/` demonstrates a package with reference content and repository-owned records.
- `checkouts/stickfoo-project/metro/apps/one/` demonstrates a project application planning package.
- `checkouts/management/_backlog/3-now/plan-migrate-planning-to-own-repos/` contains explicit repository and package scaffold templates.
- `checkouts/art-md/_guide.md`, `checkouts/art-js/_guide.md`, and `checkouts/no-comply/_guide.md` demonstrate full project monorepo guides.
- `checkouts/art-domains/_guide.md` demonstrates a planning-only repository guide.
- `checkouts/registry/_guide.md` demonstrates a data/schema repository guide.
- `checkouts/management/_guide.md` demonstrates an umbrella repository guide.
- `checkouts/stickfoo-project/_guide.md` demonstrates a project planning repository guide.
- `checkouts/ops/README.md` demonstrates a non-NPM infrastructure repository README.
- `checkouts/artificials/` demonstrates an umbrella project repository with application packages.
- `checkouts/purrpose/` and `checkouts/purrtrait/` demonstrate project/repository/package metadata at scale.
- `checkouts/workspace-tooling/` demonstrates CLI and configuration package categories.
- `checkouts/art-boards/` demonstrates child packages with package-owned planning directories.

## Proposed sequence

1. `conventions` — meta-package: validation model, existing principles, and authoring guidance.
2. `abstract-package` — stack-neutral package abstraction and composition rules.
3. `package` — concrete package record and scaffold; it extends `abstract-package`.
4. `repository` — repository shape; extends `package` and directly depends on `conventions`.
5. `knowledge` — knowledge layout and document ownership.
6. `guide`, `readme`, `license`, `npm-manifest` — reusable file conventions and policy-backed validation.
7. `application`, `library` — package extensions with distinct scaffold responsibilities.
8. `project-package` — project-specific package extension.
9. `project-repo` — project repository extension, including roadmap, backlog, and parking-lot locations.

The sequence establishes the meta and base shapes before the extensions that consume them. No convention rule is authored by this scaffold.
