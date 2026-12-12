# Conventions: Application / Package Records

**Purpose:** Make an application's deployment, environment, and infrastructure records discoverable.

**Description:** Guidance for the record types an application deploys with and where they are listed.

## Convention: Application Deployment Record

**Summary:** Create the appropriate `{kind}-deployment.art` record beside the application package record and list it in the guide's Records Management section.

**Required:**

```text
apps/example/_records/package.art
apps/example/_records/static-web-deployment.art

_guide.md
  ## Records Management
  - **Deployment:** _records/static-web-deployment.art
```

## Convention: Application Environment Records

**Summary:** Create the appropriate `{env}-environment.art` record(s) for each environment and list them in the guide's Records Management section.

**Required:**

```text
apps/example/_records/production-environment.art
apps/example/_records/staging-environment.art

_guide.md
  ## Records Management
  - **Environments:** _records/production-environment.art, _records/staging-environment.art
```

## Convention: Application Deployment Infrastructure Record

**Summary:** Create `deployment-infrastructure.art` for the application's provisioned infrastructure and list it in the guide's Records Management section.

**Required:**

```text
apps/example/_records/deployment-infrastructure.art

_guide.md
  ## Records Management
  - **Infrastructure:** _records/deployment-infrastructure.art
```
