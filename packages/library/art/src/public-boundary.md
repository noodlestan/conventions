# Conventions: Library / Public Boundary

**Purpose:** Make the supported library API reproducible from source through publication and usage.

**Description:** These rules cover library entry points, build output, manifest exports, and private implementation boundaries. Generic manifest field order and dependency pinning remain owned by the NPM manifest convention.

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

**Summary:** Keep implementation modules outside the supported public API unless the library explicitly exports them.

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
