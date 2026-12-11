# Conventions: Library / Delivery

**Purpose:** Keep library delivery outputs useful to consumers without publishing implementation or test clutter.

**Description:** These rules cover published file selection and the compatibility statement that accompanies a reusable library. Generic published-file requirements remain owned by the NPM manifest convention.

## Convention: Published Output Selection

**Summary:** Publish the consumer-facing source or build output, declarations when provided, and required documentation while excluding tests and local tooling.

**Avoid:**

```json
{
  "files": ["src", "test", "scripts", "dist"]
}
```

**Prefer:**

```json
{
  "files": ["dist", "README.md", "LICENSE-MIT", "CHANGELOG.md"]
}
```

## Convention: Compatibility Contract

**Summary:** State the runtime and consumer constraints required to use the library.

**Avoid:**

```md
Supports modern environments.
```

**Prefer:**

```json
{
  "engines": {
    "node": ">=22"
  },
  "peerDependencies": {
    "solid-js": "^1.9.17"
  }
}
```
