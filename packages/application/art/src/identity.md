# Conventions: Application / Identity

**Purpose:** Make an application's purpose and deployment responsibility discoverable.

**Description:** These rules cover application-specific package identity and deployment records. Generic package identity, README, guide, and deployment-resource formats remain owned by their respective conventions.

## Convention: Application Identity

**Summary:** Identify the package as an application and state the user-facing or operational outcome it delivers.

**Avoid:**

```md
**Purpose:** Host source code.
```

**Prefer:**

```md
**Purpose:** Demo application for Standard UI.

**Description:** Demo application showcasing the Standard UI component library.
```

## Convention: Application Deployment Record

**Summary:** Record each application deployment resource beside the application package when the application is deployable.

**Avoid:**

```text
apps/example/_records/package.art
```

**Prefer:**

```text
apps/example/_records/static-web-deployment.art
```
