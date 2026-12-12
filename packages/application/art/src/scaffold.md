# Conventions: Application / Scaffold

**Purpose:** Standardize application scaffolding.

**Description:** The governing repository installs the package-manager conventions needed to author and validate application manifests. This package does not choose a package manager.

## Convention: Package-Manager Conventions

**Summary:** Install the chosen package-manager conventions as a development dependency of the governing repository or standalone application.

**Avoid:**

```json
{
  "name": "@example/application",
  "devDependencies": {}
}
```

**Prefer:**

```json
{
  "name": "@example/application",
  "devDependencies": {
    "@noodlestan/conventions-npm-manifest": "0.2.0"
  }
}
```

Use the conventions for the actual package manager; NPM is one example, not a requirement of application conventions.

## Convention: Private Manifest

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
