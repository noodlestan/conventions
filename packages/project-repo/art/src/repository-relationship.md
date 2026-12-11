# Conventions: Project Repository / Repository Relationship

**Purpose:** Make the project's implementation and planning homes, and the repository's hosted project, mutually resolvable.

**Description:** These rules add project-home semantics to the project and repository records. Repository record fields and the root scaffold remain owned by repository conventions; project-owned package relationships remain owned by project-package conventions.

## Convention: Implementation Home

**Summary:** Name the repository hosting the project's implementation in the project record's `Repository` field.

**Avoid:**

```md
**Code:** https://github.com/noodlestan/art-md
```

**Prefer:**

```md
**Repository:** Repository: Art MD
**Code:** https://github.com/noodlestan/art-md
```

## Convention: Planning Home

**Summary:** Name the repository that hosts project planning in the project record's `Planning` field when planning is coordinated away from implementation packages.

**Avoid:**

```md
**Management:** Planning artefacts are organised by implementation package.
```

**Prefer:**

```md
**Repository:** Repository: Stickfoo Project
**Planning:** Repository: Stickfoo Project
```

## Convention: Repository Hosted Project

**Summary:** Record the project hosted by the repository as the repository record's `Owner`, tightening the repository convention's optional project relationship.

**Avoid:**

```md
## Repository: Art MD

**Owner:** Noodlestan Collective
```

**Prefer:**

```md
## Repository: Art MD

**Owner:** Project: Art MD
```
