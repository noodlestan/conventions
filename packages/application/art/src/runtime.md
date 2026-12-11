# Conventions: Application / Runtime

**Purpose:** Make an application's executable surface and operational commands explicit.

**Description:** These rules cover entry, runtime, tooling, and commands in an application manifest or guide. They do not define generic manifest field order or dependency pinning.

## Convention: Runtime Entry

**Summary:** Declare the module type and executable entry or start command required by the application's runtime.

**Avoid:**

```json
{
  "private": true
}
```

**Prefer:**

```json
{
  "private": true,
  "type": "module",
  "scripts": {
    "start": "astro"
  }
}
```

## Convention: Runtime Requirements

**Summary:** Record the Node and package-manager requirements that the application runtime actually enforces.

**Avoid:**

```json
{
  "private": true
}
```

**Prefer:**

```json
{
  "private": true,
  "engines": {
    "node": ">=22"
  },
  "packageManager": "npm@11.12.1"
}
```

## Convention: Tooling Fields

**Summary:** Keep application formatter, bundler, and build-tool configuration in the manifest or its referenced configuration.

**Avoid:**

```json
{
  "scripts": {
    "build": "node build.js"
  }
}
```

## Convention: Application Commands

**Summary:** Provide commands for the application's supported development, build, preview, test, and completion activities.

**Avoid:**

```json
{
  "scripts": {
    "dev": "vite"
  }
}
```

**Prefer:**

```json
{
  "prettier": "@noodlestan/prettier-config-astro",
  "scripts": {
    "build": "astro build"
  },
  "devDependencies": {
    "astro": "7.4.2",
    "prettier-plugin-astro": "1.1.0"
  }
}
```

**Prefer:**

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview",
    "test": "vitest",
    "ci": "npm run build && npm run test"
  }
}
```
