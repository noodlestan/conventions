# Conventions: Abstract Package / Neutrality

**Purpose:** Preserve the abstract package shape across technology stacks and resource kinds.

**Description:** These rules keep abstract package conventions independent of NPM, programming languages, frameworks, build systems, and publication mechanics.

## Convention: Stack-Neutral Shape

**Summary:** Describe the package boundary in terms of owned resources and responsibilities rather than ecosystem mechanisms.

**Avoid:**

```text
Every package must have package.json and an NPM publish script.
```

**Prefer:**

```text
Every package-shaped unit identifies its owned resources and responsibility.
```

## Convention: Concrete Policy Boundary

**Summary:** Keep publication and tool policy in conventions owned by the concrete package stack.

**Avoid:**

```md
Abstract package: publish with NPM and build with the framework CLI.
```

**Prefer:**

```md
Abstract package: define ownership and composition.
NPM package: define publication metadata.
Framework package: define framework tooling.
```
