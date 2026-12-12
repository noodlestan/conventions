# Conventions: JSX

## Mandatory Reading

:READ `@noodlestan/conventions-typescript/art/index.md`

## Conventions: JSX / Flat Code

:READ `./src/flat-code.md` for expanded rules and examples.

- **No Inline Complex Expressions** – Extend the TypeScript flat-code rule to JSX attributes: do not put function calls or compound boolean expressions directly in them; extract them into a named function first.

## Conventions: JSX / Events

:READ `./src/events.md` for expanded rules and examples.

- **Extract Multi-Line Event Handlers** – Use inline arrow handlers only for single-expression delegates; extract every longer handler to a named const function inside the component body.
- **Named Event Handler Pattern** – Local event handlers must be named `handleThingEvent`, combining the target control and the qualifier of `onEvent`.
- **Explicit Event Suppression** – Event handlers MUST call `ev.stopImmediatePropagation()` and `ev.preventDefault()` explicitly when the DOM default must be suppressed.

## Conventions: JSX / Icons

:READ `./src/icons.md` for expanded rules and examples.

- **Import Icons by Path** – Icons MUST be imported by path from `lucide-solid`, never from the barrel.
- **Icon Component Naming** – Imported icon components MUST be named with the `Icon` suffix.
