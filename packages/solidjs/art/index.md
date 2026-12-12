# Conventions: SolidJS

## Mandatory Reading

:READ `@noodlestan/conventions-jsx/art/index.md`

## Conventions: SolidJS / Props

:READ `./src/props.md` for expanded rules and examples.

- **Default Props Pattern** – Optional props with defaults MUST be declared using `PickRequired<Props, 'value'>` in a `defaultProps` const and accessed via `() => props.value ?? defaultProps.value`.
- **Parent Component Type** – Components accepting children MUST use `ParentComponent<Props>`.
- **Render Prop Type** – Render prop children MUST use the `RenderProp<T>` type from `@no-comply/solid-primitives`.

## Conventions: SolidJS / Context Providers

:READ `./src/context-providers.md` for expanded rules and examples.

- **Context Provider Wrapping** – Components that coordinate nested components MUST wrap them in a `*ContextProvider` and propagate an API object via the context value.

## Conventions: SolidJS / JSX

:READ `./src/jsx.md` for expanded rules and examples.

- **Use Show with Signals for Conditional Rendering** – Use SolidJS `<Show>` with `when={signal()}` for conditional rendering from signals; ternaries and `&&` are NOT allowed for conditional content.

## Conventions: SolidJS / Refs

:READ `./src/refs.md` for expanded rules and examples.

- **Ref Callback Pattern** – Refs MUST use the callback pattern and pass through to `props.ref?.(el)`.

## Conventions: SolidJS / Children

:READ `./src/children.md` for expanded rules and examples.

- **Single Evaluation of Children Props** – When a component accepts `props.children` (or any other `: JSX.Element` prop) it MUST NOT evaluate it more than once.
