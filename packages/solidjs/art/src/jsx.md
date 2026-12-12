# Conventions: SolidJS / JSX

**Purpose:** Make conditional rendering from signals explicit in SolidJS templates.

**Description:** Guidance for using `<Show>` with signal values instead of ternaries or `&&`.

## Convention: Use Show with Signals for Conditional Rendering

**Summary:** Use SolidJS `<Show>` with `when={signal()}` for conditional rendering from signals; ternaries and `&&` are NOT allowed for conditional content.

**Avoid:**

```tsx
{
  isVisible() && <Modal />;
}
{
  isOpen() ? <Dialog /> : null;
}
```

**Prefer:**

```tsx
<Show when={isVisible()}>
  <Modal />
</Show>

<Show when={isOpen()} fallback={null}>
  <Dialog />
</Show>
```
