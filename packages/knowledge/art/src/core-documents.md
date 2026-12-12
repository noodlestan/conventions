# Conventions: Knowledge / Core Documents

**Purpose:** Separate orientation, inventory, constraints, and consumption into complementary core documents.

**Description:** Guidance for the recurring core documents and the reader question each answers.

## Convention: Overview Orientation

**Summary:** Use `knowledge/overview.md` to orient readers to purpose, definitions, boundaries, and use cases.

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

**Summary:** Use `knowledge/components.md` to identify component responsibilities, relationships, and package links.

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

**Summary:** Use `knowledge/principles.md` to state constraints that persist across implementations.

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

## Convention: Consumer Inventory

**Summary:** Use `knowledge/consumers.md` to identify who relies on the knowledge set and how they use it.

**Avoid:**

```md
# Consumers

This package is used widely.
```

**Prefer:**

```md
# Consumers

## Parser Team

Reads design documents before changing the token contract.
```

**Note:** Consumers are optional; add the document when the audience or integration surface is not obvious from the overview.
