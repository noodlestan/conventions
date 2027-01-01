# Conventions: Typescript / Types

**Purpose:** Reduce unnecessary variation, make type structure predictable, and improve readability.

**Description:** Guidance for keeping type declarations clear and predictable.

## Convention: No Interface

**Summary:** Prefer `type` declarations; use `interface` only where its declaration-merging semantics are required.

**Avoid:**

```ts
interface User {
  name: string;
  email: string;
}
```

**Prefer:**

```ts
type User = {
  name: string;
  email: string;
};
```

**Allowed:**

```ts
// Open registry: other modules or packages may augment this interface.
export interface BlockConstructMap {
  SectionBlock: SectionBlock;
}
```

Use `interface` only when the type must remain open to declaration merging, including module or global augmentation. Name the merge site in a comment and keep any repository convention-ignore annotation where the project requires one.

## Convention: No Nested Type Declarations

**Summary:** Avoid nested type declarations. Extract non-trivial object types, inline generic arguments, and multiple compositions into named types. Simple nested objects and linear intersections may remain inline.

**Avoid:**

```ts
type User = {
  address: AbstractAddress & {
    street: string;
    city: string;
  } & Pick<ExtendedAddress, 'country'>;
};

type User = {
  addresses: Array<{
    street: string;
    city: string;
  }>;
};
```

**Prefer:**

```ts
type User = {
  address: AbstractAddress & {
    street: string;
    city: string;
  };
};
```

## Convention: Order Types by Dependency

**Summary:** Declare types before the types that use them. Types with no dependencies come first, followed by types that depend on them.

**Avoid:**

```ts
type User = {
  address: Address;
};

type Address = {
  street: string;
  city: string;
};
```

**Prefer:**

```ts
type Address = {
  street: string;
  city: string;
};

type User = {
  address: Address;
};
```
