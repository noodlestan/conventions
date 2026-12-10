# Conventions: Knowledge / Design and UX

**Purpose:** Keep detailed architecture and user-experience knowledge focused enough to guide implementation.

**Description:** Design documents explain one technical concern; UX documents explain the user's goals and observable experience, including states and accessibility.

## Convention: Focused Design Concern

**Summary:** Give each design document one architecture or implementation concern.

**Avoid:**

```md
# Design: Everything

## Data

## Build

## User Experience
```

**Prefer:**

```md
# Design: Data Flow

## Inputs

## Transform

## Outputs
```

## Convention: Goal-Centred UX

**Summary:** Give each UX document user goals, flows, states, and accessibility concerns.

**Avoid:**

```md
# Design: UX

The screen should be simple.
```

**Prefer:**

```md
# Design: UX

## User Goal

## Flow

## States

## Accessibility
```
