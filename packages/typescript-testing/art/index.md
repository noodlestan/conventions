# Conventions: TypeScript Testing

## Mandatory Reading

:READ `@noodlestan/conventions-typescript/art/index.md`

## Conventions: TypeScript Testing / TypeScript Overrides

:READ `./src/typescript-overrides.md` for expanded rules and examples.

- **No Multi-Line Nested Declarations (Relaxed)** – In test code, object and array literals passed as call arguments may stay inline, single- or multi-line, including `expect` and `toHaveBeenCalledWith` matchers.
- **No Function Calls in Literals (Relaxed)** – In test code, `vi.fn()`, `vi.spyOn`, `expect.any(...)`, fixture factory calls, and `new Date()` may appear inside literals.

## Conventions: TypeScript Testing / Naming

:READ `./src/naming.md` for expanded rules and examples.

- **Fixture Factory Naming** – Fixture factories use `make{Construct}Fixture`. Fixtures construct plain data; they never mock.
- **Mock Factory Naming** – Mock factories use `create{Subject}Mock` and live in `test/helpers/{subject}/`. Context, IO, and other object mocks follow the same pattern (`createCommandContextMock`, `createLoggerMock`).
- **Function Mock Naming** – Inline function mocks use `{functionName}Mock`; spies created with `vi.spyOn` use `{functionName}Spy`. No `make` prefix.

## Conventions: TypeScript Testing / Mocking

:READ `./src/mocking.md` for expanded rules and examples.

- **Doubles Live in Test Helpers** – Declare test doubles in `test/helpers/`, never in test files.
- **Doubles Grouped by Provenance** – Group test doubles by the source module they replace instead of collecting them in one file or directory.
- **Public API Doubles Are Published** – Expose test doubles of exported APIs through the producer package's `package.json` exports.
- **Helper Header Comments** – Document helper purpose with `/** @mocks ... */` or `/** @provides ... */` headers.
- **Grouped Mocks** – Grouping related function mocks in a `mocks` object is allowed; access them as `mocks.{functionName}`.
- **Import Style Preference** – Prefer static imports over async imports in `vi.mock()` blocks when possible.

## Conventions: TypeScript Testing / Style

:READ `./src/style.md` for expanded rules and examples.

- **Test Description Prefixes** – Test descriptions start with `WHEN`, `FOR`, or `GIVEN` in all caps.
- **Block Spacing** – Separate setup, invocation, and assertion blocks with empty lines.
