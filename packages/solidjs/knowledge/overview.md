# Overview: SolidJS Conventions

**Purpose:** Identify principles and dependencies of this conventions package.

## Principles

- Component contracts should be explicit in types, including defaults and child content.
- Coordination between nested components should be visible through an API propagated via context provider.
- Reactive values should be read at the point of use, including in markup and child content.
- Refs should compose between a component and its caller.

## Dependencies

- **Extends** `@noodlestan/conventions-jsx` — inherits the jsx conventions.
