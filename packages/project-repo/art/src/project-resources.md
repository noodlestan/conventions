# Conventions: Project Repository / Project Resources

**Purpose:** Make the project's composition and its root records discoverable together.

**Description:** These rules cover the project-side resource list and the project/repository record link. Package identity and child behavior rules remain owned by package, application, library, and project-package conventions; guide content remains owned by guide conventions.

## Convention: Project Resources

**Summary:** List the packages, applications, and child projects owned by the project in its `Resources` field.

**Avoid:**

```md
## Project: Art MD

**Purpose:** Express structured data in Markdown.
```

**Prefer:**

```md
## Project: Art MD

**Resources:**

- Package: Parser
- Package: Serializer
- Package: Constructs
```

## Convention: Root Record Integration

**Summary:** Name both the project and repository records in the root guide's record list for a project-hosting repository.

**Avoid:**

```md
## Records Management

- **Repository:** `_records/repository.art`
```

**Prefer:**

```md
## Records Management

- **Project:** `_records/project.art`
- **Repository:** `_records/repository.art`
```
