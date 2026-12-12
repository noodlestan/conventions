# Conventions: Library / Package Records

**Purpose:** Give a published library a deployment record alongside its package record.

**Description:** Guidance for the deployment record and where it is listed in the library guide.

## Convention: Library Deployment Record

**Summary:** Create the appropriate `{kind}-deployment.art` record beside the library package record and list it in the guide's Records Management section.

**Avoid:**

```text
libs/parser/
  _records/package.art
  (published, no deployment record)
```

**Required:**

```text
libs/parser/
  _records/package.art
  _records/npm-deployment.art

_guide.md
  ## Records Management
  - **Deployment:** _records/npm-deployment.art
```

**Note:** Package-manager conventions govern manifest fields; this rule governs the deployment record itself.
