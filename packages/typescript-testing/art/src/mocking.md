# Conventions: TypeScript Testing / Mocking

**Purpose:** Keep test files focused on cases by providing reusable, configurable doubles with sensible defaults.

**Description:** Guidance for placing, grouping, publishing, and annotating test doubles.

## Convention: Doubles Live in Test Helpers

**Summary:** Declare test doubles in `test/helpers/`, never in test files.

**Avoid:**

```ts
// parser.test.ts
const extractTagsMock = vi.fn(() => ({ tags: [], stripped: '' }));
```

**Prefer:**

```ts
// test/helpers/parsers/tags/extractTagsMock.ts
/** @mocks extractTags() from `src/parsers/tags` */
export const extractTagsMock = () => ({ extractTags: vi.fn() });
```

## Convention: Doubles Grouped by Provenance

**Summary:** Group test doubles by the source module they replace instead of collecting them in one file or directory.

**Avoid:**

```text
test/helpers/
└── mocks.ts  # createFieldInlineMock, extractTagsMock, ...
```

**Prefer:**

```text
test/helpers/
├── constructs/FieldInline/createFieldInlineMock.ts
└── parsers/tags/extractTagsMock.ts
```

## Convention: Public API Doubles Are Published

**Summary:** Expose test doubles of exported APIs through the producer package's `package.json` exports.

**Avoid:**

```ts
// consumer: test/helpers/parsers/tags/extractTagsMock.ts
export const extractTagsMock = () => ({ extractTags: vi.fn() });
```

**Prefer:**

```json
// producer package.json
"exports": {
  "./test-helpers/*": "./src/test/helpers/*"
}
```

**Prefer:**

```ts
// consumer test
import { extractTagsMock } from '@art-md/constructs/test-helpers/parsers/tags/extractTagsMock.js';
```

## Convention: Helpers Import Only Public Surfaces

**Summary:** Outside `test/helpers/`, helpers import only by package name — their own package's public surface (`exports["."]`) or another package's published test-helpers subpath. Never import relative paths into `src/`, and never import non-exported modules such as `private/`.

**Avoid:**

```ts
// producer: src/test/helpers/log/createOperationsLogMock.ts
import type { OperationsLog } from '../../../log/types.js';
```

**Prefer:**

```ts
import type { OperationsLog } from '@art-lib/operations';
```

Only `dist/` and `src/test/helpers/` are published, so a relative import into unpublished `src/` breaks downstream consumers (`TS2307`) even though it typechecks inside the producer repo. Runtime values a helper needs must be exported from the public surface; if a value is deliberately internal, restructure the double around public types instead of importing `private/` paths.

Relative imports _within_ `src/test/helpers/` (sibling helpers) are fine.

**Producer note:** Package-name imports resolve through the built `dist/*.d.ts`, so a self-consuming producer must build before linting/typechecking in its `ci` script (`build && lint`); linting a clean tree fails with `TS2307` on the package's own name.

## Convention: Published Files Match Exports

**Summary:** `files` in the producer's `package.json` must include every target named by `exports`, including the test-helpers subpath.

**Avoid:**

```json
// producer package.json — the ./test-helpers/* target is not in the tarball
"files": ["dist"],
"exports": { "./test-helpers/*": { "import": "./src/test/helpers/*" } }
```

**Prefer:**

```json
"files": ["dist", "src/test/helpers", "README.md", "LICENSE-MIT", "CHANGELOG.md"]
```

Publish `src/test/helpers` only — not the whole `src/` — and keep helpers src-independent per the rule above so no other `src/` files are needed downstream.

## Convention: Helper Header Comments

**Summary:** Document helper purpose with `/** @mocks ... */` or `/** @provides ... */` headers.

**Avoid:**

```ts
export const extractTagsMock = vi.fn();
```

**Prefer:**

```ts
/** @mocks extractTags */
export const extractTagsMock = vi.fn();
```

## Convention: Grouped Mocks

**Summary:** Grouping related function mocks in a `mocks` object is allowed; access them as `mocks.{functionName}`.

**Avoid:**

```ts
const parseMock = vi.fn();
const serializeMock = vi.fn();
```

**Prefer:**

```ts
const mocks = {
  parse: vi.fn(),
  serialize: vi.fn(),
};

expect(mocks.parse).toHaveBeenCalledWith(content);
```

## Convention: Import Style Preference

**Summary:** Prefer static imports over async imports in `vi.mock()` blocks when possible.

**Avoid:**

```ts
vi.mock('../io', async () => (await import('../io')) as unknown);
```

**Prefer:**

```ts
vi.mock('../io', () => ({ readInput: vi.fn() }));
```
