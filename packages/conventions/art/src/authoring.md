# Conventions: Convention Packages / Authoring

**Purpose:** Make convention packages predictable to author, read, and consume.

**Description:** Package anatomy and writing rules establish a stable entry point, expanded source, and release metadata.

## Convention: Standard Package Anatomy

**Summary:** Scaffold every package with `_guide.md`, package and deployment records, indexed and expanded art, README, changelog, license, and manifest.

**Avoid:**

```text
packages/example/
  art/index.md
  package.json
```

**Prefer:**

```text
packages/example/
  _guide.md
  _records/package.art
  _records/npm-deployment.art
  art/index.md
  art/src/example.md
  README.md
  CHANGELOG.md
  LICENSE-MIT
  package.json
```

## Convention: One Convention Outcome

**Summary:** State one observable outcome per convention and split rules that require separate outcomes.

**Avoid:**

```md
Rule: Name modules clearly, keep them small, and document every export.
```

**Prefer:**

```md
Rule: Name modules according to their exported responsibility.
```

## Convention: Avoid and Prefer Pair

**Summary:** Give each non-absolute convention a minimal `Avoid` example paired with its `Prefer` resolution.

**Avoid:**

```md
Rule: Prefer explicit dependencies.
```

**Prefer:**

````md
Rule: Declare a broader package as a dependency when specialising it.

**Avoid:**

```json
{ "dependencies": {} }
```
````

**Prefer:**

```json
{ "dependencies": { "@example/base": "^1.0.0" } }
```

```

```
