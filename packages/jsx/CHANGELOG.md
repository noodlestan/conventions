# CHANGELOG

## 0.2.0

### Changed

- **Events / Extract Multi-Line Event Handlers** – Merged **Inline Handlers for Single Expressions Only** into this rule.
- **Flat Code / No Inline Complex Expressions** – Reworded to extend the TypeScript flat-code rule.

### Removed

- **SolidJS Framework / Use Show for Conditional Rendering** – Moved to `@noodlestan/conventions-solidjs`.
- **Refs / Ref Callback Pattern** – Moved to `@noodlestan/conventions-solidjs`.
- **Children / Single Evaluation of Children Props** – Moved to `@noodlestan/conventions-solidjs`.
- **Events / Inline Handlers for Single Expressions Only** – Merged into **Extract Multi-Line Event Handlers**.

### Documented

- **Groups:** Purpose and Description added to each group.
- **Overview:** Principles re-derived from the remaining group purposes.

## 0.0.1

### Added

- **Flat Code** – Inline complex expressions extracted into named functions.
- **SolidJS Framework** – Conditional rendering with the SolidJS `<Show>` component.
- **Events** – Handler placement, naming, and explicit suppression.
- **Icons** – Path-based imports and `Icon` suffix naming.
- **Refs** – Callback refs forwarding to caller-provided handlers.
- **Forms** – Explicit event binding on native `<select>` elements.
- **Children** – Single evaluation of child content.
