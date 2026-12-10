# Conventions: Knowledge / Index Groups

**Purpose:** Make a knowledge index predictable to scan and sufficient to classify its resources.

**Description:** Indexes group links by resource kind and use each row's purpose to tell readers why the resource exists.

## Convention: Purpose-Based Index Groups

**Summary:** Group indexed resources by their kind and reading purpose.

**Avoid:**

```md
## Files

- [overview.md](overview.md)
- [adr/choice.md](adr/choice.md)
```

**Prefer:**

```md
## Documents

- [overview.md](overview.md) — System orientation

## Decision Records

- [adr/choice.md](adr/choice.md) — Adopted architectural choice
```

## Convention: Focused Group Boundaries

**Summary:** Keep each index group limited to one resource kind or closely related purpose.

**Avoid:**

```md
## Design and Everything Else

- [design/data.md](design/data.md)
- [adr/data.md](adr/data.md)
```

**Prefer:**

```md
## Design Documents

- [design/data.md](design/data.md) — Data design

## Decision Records

- [adr/data.md](adr/data.md) — Data decision
```
