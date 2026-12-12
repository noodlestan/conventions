# Overview

**Purpose:** Identify principles and dependencies of this conventions package.

## Principles

- A package's structure, index, and declarations should agree so its conventions stay navigable.
- Each rule should have one owning package; specialized packages refine inherited rules instead of copying them, and tool settings stay with the tool.
- Rules should state one observable outcome and show it, so the index is enough to apply them.
- Examples should be minimal and show the rule in code, not just describe it.
- Principles should convey intent while dependencies make inheritance and requirements explicit.

## Dependencies

- **Extends** `@noodlestan/conventions-package` — inherits the concrete package scaffold and adds conventions-specific authoring rules.
