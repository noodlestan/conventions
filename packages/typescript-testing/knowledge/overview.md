# Overview: TypeScript Testing Conventions

**Purpose:** Identify principles and dependencies of this conventions package.

## Principles

- Test cases should read consistently enough to scan and compare.
- Test files should be focused on test cases and not on setting up test doubles
- Test data should reveal at a glance whether it is real or faked.
- A producer should supply the doubles for its own API; consumers should import them rather than reinvent them.
- Test doubles should be reusable, configurable, and mock default behaviours aligned with the most common use cases.
- Inherited TypeScript rules should bend only where test idioms genuinely conflict with them.

## Dependencies

- **Extends** `@noodlestan/conventions-typescript` — inherits the typescript conventions.
