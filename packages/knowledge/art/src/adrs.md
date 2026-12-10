# Conventions: Knowledge / Architectural Decisions

**Purpose:** Preserve the rationale and effects of adopted architectural choices.

**Description:** Architectural decision records capture the problem context, decision lifecycle, selected choice, and consequences rather than acting as general design documents.

## Convention: Decision Record Context

**Summary:** Record the context that makes an adopted architectural decision necessary.

**Avoid:**

```md
# ADR: Storage

**Decision:** Use the selected store.
```

**Prefer:**

```md
# ADR: Storage

**Status:** Accepted

## Context

The system needs durable, queryable state.
```

## Convention: Decision Record Consequences

**Summary:** Record the status, decision, and consequences of an adopted choice.

**Avoid:**

```md
## Decision

Use the selected approach.
```

**Prefer:**

```md
**Status:** Accepted

## Decision

Use the selected approach.

## Consequences

- The chosen boundary becomes the integration contract.
- The rejected alternative is no longer the default.
```
