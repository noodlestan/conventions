# Conventions Inventory

> ⚠️ Auto-generated, do not modify.

The repository hosts 15 convention packages under `packages/`. Each package owns
its documents and declares its dependencies as npm dependencies; the authoritative
shape is in each package's `_records/package.art`.

## Convention Packages

| Name / Package                                                    | Version | Published   | Depends on                                                                                                                                           | Index                                      |
| ----------------------------------------------------------------- | ------- | ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ |
| Application — `@noodlestan/conventions-application`               | 0.2.0   | unpublished | `@noodlestan/conventions-package`                                                                                                                    | [index](./application/art/index.md)        |
| Commits — `@noodlestan/conventions-commits`                       | 0.2.0   | 0.0.1       | —                                                                                                                                                    | —                                          |
| Convention Package — `@noodlestan/conventions-conventions`        | 0.2.0   | unpublished | `@noodlestan/conventions-package`                                                                                                                    | [index](./conventions/art/index.md)        |
| JSX — `@noodlestan/conventions-jsx`                               | 0.2.0   | 0.0.1       | `@noodlestan/conventions-typescript`                                                                                                                 | [index](./jsx/art/index.md)                |
| Knowledge — `@noodlestan/conventions-knowledge`                   | 0.2.0   | unpublished | —                                                                                                                                                    | [index](./knowledge/art/index.md)          |
| Library — `@noodlestan/conventions-library`                       | 0.2.0   | unpublished | `@noodlestan/conventions-package`                                                                                                                    | [index](./library/art/index.md)            |
| NPM Manifest — `@noodlestan/conventions-npm-manifest`             | 0.2.0   | unpublished | —                                                                                                                                                    | [index](./npm-manifest/art/index.md)       |
| Package — `@noodlestan/conventions-package`                       | 0.2.0   | unpublished | `@noodlestan/conventions-knowledge`                                                                                                                  | [index](./package/art/index.md)            |
| Project Package — `@noodlestan/conventions-project-package`       | 0.2.0   | unpublished | `@noodlestan/conventions-npm-manifest`, `@noodlestan/conventions-package`                                                                            | [index](./project-package/art/index.md)    |
| Project Repository — `@noodlestan/conventions-project-repository` | 0.2.0   | unpublished | `@noodlestan/conventions-knowledge`, `@noodlestan/conventions-npm-manifest`, `@noodlestan/conventions-package`, `@noodlestan/conventions-repository` | [index](./project-repository/art/index.md) |
| Repository — `@noodlestan/conventions-repository`                 | 0.2.0   | unpublished | `@noodlestan/conventions-package`                                                                                                                    | [index](./repository/art/index.md)         |
| SCSS — `@noodlestan/conventions-scss`                             | 0.2.0   | 0.0.1       | —                                                                                                                                                    | [index](./scss/art/index.md)               |
| SolidJS — `@noodlestan/conventions-solidjs`                       | 0.2.0   | 0.0.1       | `@noodlestan/conventions-jsx`                                                                                                                        | [index](./solidjs/art/index.md)            |
| TypeScript — `@noodlestan/conventions-typescript`                 | 0.2.0   | 0.1.0       | —                                                                                                                                                    | [index](./typescript/art/index.md)         |
| TypeScript Testing — `@noodlestan/conventions-typescript-testing` | 0.2.0   | unpublished | `@noodlestan/conventions-typescript`                                                                                                                 | [index](./typescript-testing/art/index.md) |

## How to update this index

```bash
npm run generate:package-index
```
