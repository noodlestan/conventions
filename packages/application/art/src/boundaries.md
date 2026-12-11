# Conventions: Application / Boundaries

**Purpose:** Prevent an application from being mistaken for a published library or a workspace root.

**Description:** These rules cover application privacy, resource boundaries, and dependency roles. Generic package and manifest conventions remain inherited or referenced rather than repeated.

## Convention: Private Manifest Posture

**Summary:** Mark an application manifest private so it is not published as a library package.

**Forbidden:**

```json
{
  "private": false,
  "publishConfig": {
    "access": "public"
  }
}
```

## Convention: Application Boundary

**Summary:** Keep application source, assets, configuration, and deployment resources in distinct discoverable locations.

**Avoid:**

```text
apps/example/src/assets-and-deployment.ts
```

**Prefer:**

```text
apps/example/src/
apps/example/assets/
apps/example/astro.config.mjs
apps/example/_records/static-web-deployment.art
```

## Convention: Dependency Boundary

**Summary:** Keep runtime dependencies in `dependencies`, application tooling in `devDependencies`, and external planning metadata in `artDependencies`.

**Avoid:**

```json
{
  "dependencies": {
    "vite": "8.3.5",
    "planning-repository": "file:../../planning"
  }
}
```

**Prefer:**

```json
{
  "dependencies": {
    "solid-js": "1.9.17"
  },
  "devDependencies": {
    "vite": "8.3.5"
  },
  "artDependencies": [
    {
      "type": "planning",
      "repository": "noodlestan/stickfoo-project"
    }
  ]
}
```
