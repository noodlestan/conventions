# Conventions Inventory

> ⚠️ Auto-generated, do not modify.

The repository hosts 17 convention packages under `packages/`. Each package owns
its documents and declares its dependencies as npm dependencies; the authoritative
shape is in each package's `_records/package.art`.

## Convention Packages

| Name / Package                                                | Version | Published   | Depends on                                                                                                                                                                                                           | Index                                    |
| ------------------------------------------------------------- | ------- | ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------- |
| Abstract Package — `@noodlestan/conventions-abstract-package` | 0.1.0   | unpublished | `@noodlestan/conventions-conventions`                                                                                                                                                                                | [index](./abstract-package/art/index.md) |
| Application — `@noodlestan/conventions-application`           | 0.1.0   | unpublished | `@noodlestan/conventions-guide`, `@noodlestan/conventions-knowledge`, `@noodlestan/conventions-license`, `@noodlestan/conventions-npm-manifest`, `@noodlestan/conventions-package`, `@noodlestan/conventions-readme` | [index](./application/art/index.md)      |
| Commits — `@noodlestan/conventions-commits`                   | 0.0.1   | 0.0.1       | —                                                                                                                                                                                                                    | —                                        |
| Convention Package — `@noodlestan/conventions-conventions`    | 0.1.0   | unpublished | —                                                                                                                                                                                                                    | [index](./conventions/art/index.md)      |
| Guide — `@noodlestan/conventions-guide`                       | 0.1.0   | unpublished | `@noodlestan/conventions-conventions`, `@noodlestan/conventions-package`, `@noodlestan/conventions-repository`                                                                                                       | [index](./guide/art/index.md)            |
| JSX — `@noodlestan/conventions-jsx`                           | 0.0.1   | 0.0.1       | `@noodlestan/conventions-typescript`                                                                                                                                                                                 | [index](./jsx/art/index.md)              |
| Knowledge — `@noodlestan/conventions-knowledge`               | 0.1.0   | unpublished | `@noodlestan/conventions-conventions`                                                                                                                                                                                | [index](./knowledge/art/index.md)        |
| Library — `@noodlestan/conventions-library`                   | 0.1.0   | unpublished | `@noodlestan/conventions-guide`, `@noodlestan/conventions-knowledge`, `@noodlestan/conventions-license`, `@noodlestan/conventions-npm-manifest`, `@noodlestan/conventions-package`, `@noodlestan/conventions-readme` | [index](./library/art/index.md)          |
| License — `@noodlestan/conventions-license`                   | 0.1.0   | unpublished | `@noodlestan/conventions-conventions`                                                                                                                                                                                | [index](./license/art/index.md)          |
| NPM Manifest — `@noodlestan/conventions-npm-manifest`         | 0.1.0   | unpublished | `@noodlestan/conventions-package`, `@noodlestan/conventions-repository`                                                                                                                                              | [index](./npm-manifest/art/index.md)     |
| Package — `@noodlestan/conventions-package`                   | 0.1.0   | unpublished | `@noodlestan/conventions-abstract-package`                                                                                                                                                                           | [index](./package/art/index.md)          |
| README — `@noodlestan/conventions-readme`                     | 0.1.0   | unpublished | `@noodlestan/conventions-package`, `@noodlestan/conventions-repository`                                                                                                                                              | [index](./readme/art/index.md)           |
| Repository — `@noodlestan/conventions-repository`             | 0.1.0   | unpublished | `@noodlestan/conventions-conventions`, `@noodlestan/conventions-package`                                                                                                                                             | [index](./repository/art/index.md)       |
| SCSS — `@noodlestan/conventions-scss`                         | 0.0.1   | 0.0.1       | —                                                                                                                                                                                                                    | [index](./scss/art/index.md)             |
| SolidJS — `@noodlestan/conventions-solidjs`                   | 0.0.1   | 0.0.1       | `@noodlestan/conventions-jsx`                                                                                                                                                                                        | [index](./solidjs/art/index.md)          |
| TypeScript — `@noodlestan/conventions-typescript`             | 0.1.0   | 0.1.0       | —                                                                                                                                                                                                                    | [index](./typescript/art/index.md)       |
| Unit Tests — `@noodlestan/conventions-unit-tests`             | 0.1.0   | 0.1.0       | `@noodlestan/conventions-typescript`                                                                                                                                                                                 | [index](./unit-tests/art/index.md)       |

## How to update this index

```bash
npm run generate:package-index
```
