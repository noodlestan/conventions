# Conventions: SolidJS / Props

**Purpose:** Make component prop contracts clear to callers and to the compiler.

**Description:** Guidance for prop typing, defaults, and child-content contracts.

## Convention: Default Props Pattern

**Summary:** Optional props with defaults MUST be declared using `PickRequired<Props, 'value'>` in a `defaultProps` const and accessed via `() => props.value ?? defaultProps.value`.

**Avoid:**

```tsx
const MyComponent = (props: Props) => {
  const value = () => props.value ?? 'default';
};
```

**Prefer:**

```tsx
type Props = {
  value?: string;
};

const defaultProps = {
  value: 'default',
} as PickRequired<Props, 'value'>;

const MyComponent = (props: Props) => {
  const value = () => props.value ?? defaultProps.value;
};
```

## Convention: Parent Component Type

**Summary:** Components accepting children MUST use `ParentComponent<Props>`.

**Required:**

```tsx
const MyComponent: ParentComponent<Props> = props => {
  // props.children is available
};
```

## Convention: Render Prop Type

**Summary:** Render prop children MUST use the `RenderProp<T>` type from `@no-comply/solid-primitives`.

**Avoid:**

```tsx
type Props = {
  children: (api: FieldAPI) => JSX.Element;
};
```

**Prefer:**

```tsx
import { RenderProp } from '@no-comply/solid-primitives';

type Props = {
  children: RenderProp<{ field: FieldAPI }>;
};
```
