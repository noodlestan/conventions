# Conventions: Project Package / Behavior

**Purpose:** Keep project ownership separate from application and library behavior.

**Description:** A project-owned package may be an application, library, CLI, test package, or another concrete package. The corresponding behavior package owns those rules; this package only records the project relationship.

## Convention: Behavior Composition

**Summary:** Apply application or library conventions according to the package's behavior while using project-package conventions for ownership context.

**Avoid:**

```md
**Owner:** Project: Art MD
**Purpose:** Reusable parser library.
**Private:** false
```

**Prefer:**

```md
**Owner:** Project: Art MD
**Path:** `libs/parser/`
```

```text
Apply project-package + library conventions.
```
