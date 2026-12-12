# Conventions: Knowledge / Authoring

**Purpose:** Keep knowledge documents focused, independent, stable, and current.

**Description:** Guidance for single-concern documents, controlled redundancy, and the exclusion of transient or obsolete content.

## Convention: Focused Design Documents

**Summary:** Give each design document one architecture or implementation concern.

**Avoid:**

```md
One document:

# Design: Everything

## Data

## Build

## User Experience
```

**Prefer:**

```md
Different documents:

# Design: Data Flow

# Design: Build Pipeline
```

## Convention: Controlled Redundancy

**Summary:** Keep documents independent: overviews may summarise and design documents may expand ADRs, but no other redundancy is allowed.

**Avoid:**

```text
overview.md    — field-by-field design detail
principles.md  — the same design rules restated as principles
design/flow.md — a third copy of the overview's detail
adr/flow.md    — repeats the design's reasoning instead of deciding it
```

**Prefer:**

```text
overview.md    — one-line pointer in a scoped section
principles.md  — the constraint, stated once
adr/flow.md    — the load-bearing choice and its rationale
design/flow.md — how the choice is realised, expanding the ADR
```

## Convention: No Transient State

**Summary:** Keep short-lived work state out of knowledge documents.

**Forbidden:**

```text
- Plan: _backlog/plan-migrate-store.md
- Commit: 4f2a91c
- Task: KN-42
- Status: in progress
```

**Prefer:**

```text
State the resulting contract, not the work that produced it.
```

**Note:** Lifecycle status is not transient work state: inventory documents may list planned or deprecated components when marked `PLANNED` or `DEPRECATED`.

## Convention: No Historical Record

**Summary:** State the current design as if it had always been so: delete revoked ADRs and remove references to superseded designs.

**Avoid:**

```text
design/flow.md: "The old flow used X; we now use Y."
adr/storage.md: "Revoked — replaced by adr/storage/new.md"
design/flow.md: "See the previous approach in design/legacy-flow.md"
```

**Prefer:**

```text
design/flow.md
  ## Flow
  The flow uses Y.
```

**Note:** History lives outside the knowledge set; knowledge documents describe the state that stands now.
