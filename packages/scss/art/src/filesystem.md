# Conventions: SCSS / Filesystem

**Purpose:** Keep component styles colocated with the component they style.

**Description:** Guidance for style file names and locations.

## Convention: Component Style Co-location

**Summary:** Styles for a component MUST be named `[ComponentName].module.scss` and co-located with the component directory.

**Avoid:**

```scss
// styles/components/checkbox.scss
.checkbox { ... }
```

**Prefer:**

```scss
// src/components/Checkbox/Checkbox.module.scss
.Checkbox { ... }
```
