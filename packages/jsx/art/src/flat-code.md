# Conventions: JSX / Flat Code

**Purpose:** Keep JSX markup readable by putting composed logic behind named functions.

**Description:** Guidance for extracting composed expressions out of JSX attributes and children.

## Convention: No Inline Complex Expressions

**Summary:** Extend the TypeScript flat-code rule to JSX attributes: do not put function calls or compound boolean expressions directly in them; extract them into a named function first.

**Avoid:**

```tsx
<Show when={foo()?.length && !props.bar}>
  <Menu>...</Menu>
</Show>
```

**Prefer:**

```tsx
const showMenu = () => foo()?.length && !props.bar;

<Show when={showMenu()}>
  <Menu>...</Menu>
</Show>;
```
