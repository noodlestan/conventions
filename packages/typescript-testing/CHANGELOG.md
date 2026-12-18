# CHANGELOG

## Unreleased

### Changed

- **Mocking** – Helpers import only public package surfaces (never relative `src/` paths or non-exported `private/` modules), and producer `files` must include every `exports` target (`dist` plus `src/test/helpers`, not the whole `src/`).

## 0.2.0

### Changed

- Renamed the package from `@noodlestan/conventions-unit-tests` to `@noodlestan/conventions-typescript-testing`.
- **TypeScript Overrides** – Split into one relaxed rule per TypeScript convention.
- **{Rule} (Relaxed)** – Name each override this way and declare it via an `Overrides:` field.

### Added

- **Mocking** – Doubles live in `test/helpers/`, group by source provenance, and publish doubles of exported APIs from the producer package.

### Removed

- **Structure** – Removed the group and its workspace-specific **Helper Grouping** rule.

### Documented

- **Overview:** Principles re-derived from the group purposes.
- **Guide:** Recommended Reading, Package Layout, Records Management, and Operating Instructions.

## 0.0.1

### Added

- **Naming** – Fixture factories, mock factories, and function mock naming.
- **Structure** – Helper grouping under `test/helpers/{domain}/`.
- **Mocking** – Grouped mocks, `vi.mock` import style, and helper headers.
- **Style** – Test description prefixes and block spacing.
- **TypeScript Overrides** – Test exemptions from TypeScript conventions.
