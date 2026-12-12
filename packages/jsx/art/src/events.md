# Conventions: JSX / Events

**Purpose:** Make event handling in components predictable and easy to follow.

**Description:** Guidance for the placement, naming, and suppression of event handlers in JSX.

## Convention: Extract Multi-Line Event Handlers

**Summary:** Use inline arrow handlers only for single-expression delegates; extract every longer handler to a named const function inside the component body.

**Avoid:**

```tsx
<button
  onClick={() => {
    setCount(count() + 1);
    logEvent('click');
  }}
>
  Click
</button>
```

**Prefer:**

```tsx
const handleButtonClick = () => {
  setCount(count() + 1);
  logEvent('click');
};

<button onClick={handleButtonClick}>Click</button>;
<button onClick={() => doSomething()}>Reset</button>;
```

## Convention: Named Event Handler Pattern

**Summary:** Local event handlers must be named `handleThingEvent`, combining the target control and the qualifier of `onEvent`.

**Avoid:**

```tsx
const onPress = () => {};
const click = () => {};
```

**Prefer:**

```tsx
const handleTogglePress = () => {};
const handleButtonClick = () => {};

<ToggleButton onPress={handleTogglePress} />
<Button onClick={handleButtonClick} />
```

## Convention: Explicit Event Suppression

**Summary:** Event handlers MUST call `ev.stopImmediatePropagation()` and `ev.preventDefault()` explicitly when the DOM default must be suppressed.

**Avoid:**

```tsx
const handleSubmit = ev => {
  // Missing explicit suppression
  processForm();
};
```

**Prefer:**

```tsx
const handleSubmit = ev => {
  ev.preventDefault();
  ev.stopImmediatePropagation();
  processForm();
};
```
