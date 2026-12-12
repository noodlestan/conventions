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
