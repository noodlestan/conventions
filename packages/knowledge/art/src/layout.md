# Conventions: Knowledge / Layout

**Purpose:** Give every knowledge set one stable entry point, predictable indexes, and an unambiguous owner for each resource.

**Description:** Guidance for the mandatory core, subject directories, index grouping, and two-way reachability of owned resources.

## Convention: Mandatory Knowledge Core

**Summary:** Require `knowledge/index.md` and `knowledge/overview.md`; all other knowledge resources are optional.

**Avoid:**

```text
knowledge/
  design/
  adr/
```

**Prefer:**

```text
knowledge/
  index.md
  overview.md
  design/
  adr/
```

## Convention: Subject Directory Ownership

**Summary:** Keep a knowledge resource under the directory whose subject owns it.

**Avoid:**

```text
knowledge/
  design.md
  ux/
```

**Prefer:**

```text
knowledge/
  design/
    architecture.md
  ux/
    flow.md
```

## Convention: Purpose-Based Index Groups

**Summary:** Group indexed resources by their kind and reading purpose.

**Avoid:**

```text
index.md
  ## Files
    overview.md
    adr/choice.md       # mixed kinds, no stated purpose
```

**Prefer:**

```text
index.md
  ## Documents
    overview.md — system orientation
  ## Decision Records
    adr/choice.md — adopted architectural choice
```

**Note:** `templates/index-example.md` holds a real index grouped by kind with a purpose for each row.

## Convention: Focused Group Boundaries

**Summary:** Keep each index group limited to one resource kind or closely related purpose.

**Avoid:**

```text
  ## Design and Everything Else
    design/data.md
    adr/data.md         # different kind
```

**Prefer:**

```text
  ## Design Documents
    design/data.md
  ## Decision Records
    adr/data.md
```

## Convention: Indexed Resource Existence

**Summary:** Ensure every indexed resource exists at its declared path.

**Avoid:**

```text
index row: design/missing.md
on disk:   (absent)
```

**Prefer:**

```text
on disk:   design/data.md
index row: design/data.md — data design
```

## Convention: Owned Resource Reachability

**Summary:** Ensure every owned knowledge resource is reachable from an index.

**Avoid:**

```text
on disk: design/data.md
index:   ## Documents → overview.md
         design/data.md → not listed
```

**Prefer:**

```text
on disk: design/data.md
index:   ## Design Documents → design/data.md — data design
```
