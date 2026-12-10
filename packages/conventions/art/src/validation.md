# Conventions: Convention Packages / Validation

**Purpose:** Detect incomplete, inconsistent, or policy-duplicating convention packages before release.

**Description:** Validation covers the package resource, references, ownership, dependency direction, and separation from external enforcement.

## Convention: Complete Resource Validation

**Summary:** Validate records, layout, index/source agreement, references, manifest, README, changelog, license, and package policy together.

**Avoid:**

```text
Validation: package.json parses.
```

**Prefer:**

```text
Validation: records + layout + references + metadata + policy pass together.
```

## Convention: Policy Separation

**Summary:** Keep deterministic enforcement in the policy-owning tool or repository instead of duplicating it as convention prose.

**Avoid:**

```md
### Convention: Formatting

Run the formatter with these exact configuration flags.
```

**Prefer:**

```md
### Convention: Stable Line Structure

Keep related declarations together so the code remains easy to scan.
```

## Convention: Missing Policy Request

**Summary:** Request an authoritative example before encoding a required policy that has no established owner or source.

**Avoid:**

```md
### Convention: Deployment Policy

TODO: invent the missing deployment policy here.
```

**Prefer:**

```text
Policy input: deployment owner and authoritative example requested.
Convention rule: pending until the policy is supplied.
```
