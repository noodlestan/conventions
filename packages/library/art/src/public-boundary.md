# Conventions: Library / Public Boundary

**Purpose:** Make the supported library API reproducible from source through publication and usage.

**Description:** Guidance for the boundary between a library's public API and its implementation.

## Convention: Public Entry Alignment

**Summary:** Align each documented public import with a source entry, its build output, and a matching manifest export.

**Avoid:**

```text
README: import { parse } from "@scope/parser/core"
exports: "./core": "./dist/core.js"
source:  src/index.ts
```

**Prefer:**

```text
README: import { parse } from "@scope/parser"
exports: ".": "./dist/index.js"
source:  src/index.ts
build:   dist/index.js
```

## Convention: Private Implementation Boundary

**Summary:** Export only supported public modules from the manifest; keep implementation modules out of `exports`.

**Avoid:**

```json
{
  "exports": {
    ".": "./dist/index.js",
    "./internal/parser": "./dist/internal/parser.js"
  }
}
```

**Prefer:**

```json
{
  "exports": {
    ".": "./dist/index.js"
  }
}
```
