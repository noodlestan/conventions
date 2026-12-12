# Conventions: SolidJS / Context Providers

**Purpose:** Make coordination between a component and the components it owns explicit.

**Description:** Guidance for exposing a coordinating component's API through context.

## Convention: Context Provider Wrapping

**Summary:** Components that coordinate nested components MUST wrap them in a `*ContextProvider` and propagate an API object via the context value.

**Required:**

```tsx
const Field = (props: FieldProps) => {
  const api = createFieldAPI();

  return <FieldContextProvider value={api}>{props.children}</FieldContextProvider>;
};
```
