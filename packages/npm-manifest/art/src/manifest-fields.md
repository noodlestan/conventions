# Conventions: NPM Manifest / Manifest Fields

**Purpose:** Apply the Ops manifest policy consistently to repository roots and public packages.

**Description:** Guidance for the manifest fields governed by external policy.

## Convention: Root Versus Package Fields

**Summary:** Place root-only fields in the workspace-root manifest and package-only fields in package manifests.

Root-only fields include `packageManager`, `devEngines`, `workspaces`, and `artDependencies`. Package-only fields include `publishConfig`, `files`, `sideEffects`, and entry points.

**Avoid:**

```json
{
  "name": "noodlestan/art-md",
  "publishConfig": {
    "access": "public"
  }
}
```

**Prefer:**

```json
{
  "name": "noodlestan/art-md",
  "workspaces": ["libs/**"]
}
```

## Convention: Canonical Field Order

**Summary:** Order manifest keys according to `$OPS/knowledge/design/npm-manifests.md`.

**Avoid:**

```json
{
  "scripts": {},
  "name": "@art-md/parser",
  "dependencies": {}
}
```

**Prefer:**

```json
{
  "name": "@art-md/parser",
  "scripts": {},
  "dependencies": {}
}
```

The policy order places identity and metadata first, repository and publication fields next, tooling and entry fields after that, then `scripts` and dependencies.

## Convention: Dependency Declaration and Pinning

**Summary:** Declare each dependency in the kind required by Ops, with exact versions for `dependencies` and `devDependencies` and caret ranges for `peerDependencies`.

**Avoid:**

```json
{
  "dependencies": {
    "mdast-util-from-markdown": "^2.1.0"
  },
  "peerDependencies": {
    "solid-js": "1.9.17"
  }
}
```

**Prefer:**

```json
{
  "dependencies": {
    "mdast-util-from-markdown": "2.1.0"
  },
  "peerDependencies": {
    "solid-js": "^1.9.17"
  }
}
```

Commons Peer validates that every dependency named by a record's dependency sets is present in the matching kind at the pinned version.

## Convention: Required Published Files

**Summary:** Include `README.md`, `LICENSE-MIT`, and `CHANGELOG.md` in every public package's `files` array.

**Avoid:**

```json
{
  "name": "@art-md/parser",
  "files": ["dist"]
}
```

**Prefer:**

```json
{
  "name": "@art-md/parser",
  "files": ["src", "dist", "README.md", "LICENSE-MIT", "CHANGELOG.md"]
}
```

## Convention: Compatibility Fields

**Summary:** Declare runtime constraints in `engines` and framework requirements in `peerDependencies`.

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
