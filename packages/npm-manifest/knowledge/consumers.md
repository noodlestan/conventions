# Consumers: NPM Manifest Conventions

## Authoritative examples

- Root workspace: `checkouts/art-md/package.json`
- Alternate root workspace: `checkouts/art-js/package.json`
- Public library: `checkouts/art-md/libs/parser/package.json`
- CLI package: `checkouts/art-md/cli/bin/package.json`
- Private application: `checkouts/no-comply/apps/standard-ui-demo/package.json`

## Policy sources

- `checkouts/ops/knowledge/design/manifests.md`
- `checkouts/ops/knowledge/design/manifest-policy.md`
- `checkouts/ops/knowledge/design/dependency-sets.md`
- `checkouts/ops/knowledge/design/art-dependencies.md`

## Record-derived text

- `checkouts/art-md/_records/repository.art` `Description` → `checkouts/art-md/package.json` `description`.
- `checkouts/art-md/libs/parser/_records/package.art` `Description` → `checkouts/art-md/libs/parser/package.json` `description`.
- `checkouts/art-md/libs/parser/_records/package.art` `Canonical Name` and `Path` → package manifest `name` and `repository.directory`.
- `checkouts/art-boards/_records/repository.art` `Description` → `checkouts/art-boards/package.json` `description`.
