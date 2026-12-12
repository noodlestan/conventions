# Conventions: Knowledge / Architectural Decisions

**Purpose:** Preserve load-bearing decisions with their rationale so future readers can find them and understand what they commit to.

**Description:** Guidance for ADR shape, wording, topic grouping, and scope.

## Convention: ADR Shape

**Summary:** Make status and decision mandatory in an ADR; context and consequences are optional.

**Required:**

```text
# ADR: {Choice}

**Status:** Accepted

## Decision

{Chosen approach}
```

**Note:** Context explains why the choice was needed; consequences record what follows from it.

## Convention: ADR Wording

**Summary:** State the decision in prose with minimal usage of symbols, rather than symbol-only fragments or symbol-heavy prose.

**Avoid:**

```text
A -> B; C => D; E / F
```

**Avoid:**

```md
The `parser` hands its `AST` to `serializer()` which generates `output` via `Codec.output()`.
```

**Prefer:**

```md
The parser hands its AST to `serializer()`; the serializer owns output formatting.
```

## Convention: ADRs Grouped by Topic

**Summary:** Group ADRs under a topic file so related decisions stay together.

**Avoid:**

```text
knowledge/adr/
  storage-framework.md
  storage-format.md
  auth-strategy.md
  auth-dependencies.md
```

**Prefer:**

```text
knowledge/adr/
  storage.md
    ## Store
    ## Format
  auth.md
    ## Strategy
    ## Dependencies
```

## Convention: ADR Scope

**Summary:** Reserve ADRs for architectural decisions; put design decisions in a design document.

**Avoid:**

```text
knowledge/adr/api-methods.md
```

**Prefer:**

```text
knowledge/design/api.md  ## Methods
```

**Note:** An ADR records a durable choice that constrains the system's shape; a design document explains how part of that shape is realised.
