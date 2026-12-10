# Conventions: Knowledge / Core Documents

**Purpose:** Separate orientation, component inventory, and durable constraints into complementary core documents.

**Description:** Overview, components, and principles recur across observed knowledge sets because each answers a different reader question without replacing the others.

## Convention: Overview Orientation

**Summary:** Use an overview to orient readers to purpose, definitions, boundaries, and use cases.

**Avoid:**

```md
# Overview

The system has several parts.
```

**Prefer:**

```md
# Overview

**Purpose:** Explain what the system is for.

## Definitions

## Boundaries

## Use Cases
```

## Convention: Component Inventory

**Summary:** Use components to identify responsibilities, relationships, and package links.

**Avoid:**

```md
# Components

- Parser
- Registry
```

**Prefer:**

```md
# Components

## Parser

**Responsibility:** Transform input into the shared representation.

**Relationships:** Consumes the registry and produces documents.

**Package:** `@example/parser`
```

## Convention: Durable Principles

**Summary:** Use principles to state constraints that persist across implementations.

**Avoid:**

```md
# Principles

Use the current implementation.
```

**Prefer:**

```md
# Principles

## Explicit Boundaries

Components communicate through named contracts.
```
