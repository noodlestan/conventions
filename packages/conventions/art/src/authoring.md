# Conventions: Convention Packages / Authoring

**Purpose:** Keep each convention unambiguous and directly applicable, supported by effective examples.

**Description:** Guidance for framing groups, stating rules, and demonstrating them with examples.

## Convention: Group Purpose and Description

**Summary:** State the outcome a group delivers in its `Purpose` and the scope it covers in its `Description`, without enumerating its rules.

**Avoid:**

```md
**Purpose:** Describe the naming conventions.

**Description:** Naming conventions for fixtures, mocks, function mocks, doubles, and spies.
```

**Prefer:**

```md
**Purpose:** Help readers distinguish real test data from test doubles.

**Description:** Naming conventions for fixtures, mocks, and other test helpers.
```

## Convention: One Convention Outcome

**Summary:** State one observable outcome per convention and split rules that require separate outcomes.

**Avoid:**

```md
Rule: Name modules clearly, keep them small, and document every export.
```

**Prefer:**

```md
Rule: Name modules according to their exported responsibility.
```

## Convention: Mandatory Examples

**Summary:** Give each convention at least one of `Avoid`, `Prefer`, `Forbidden`, or `Required`; `Avoid` and `Forbidden` may repeat. Add a `Note` only when the rationale is obscure.

**Avoid:**

```md
Rule: Prefer explicit dependencies.
```

**Prefer:**

````md
Rule: Declare a broader package as a dependency when specialising it.

**Prefer:**

```json
{ "dependencies": { "@example/base": "1.0.0" } }
```
````

Use `Forbidden` only when no in-place variant is acceptable. Use `Required` when the rule is absolute and positive. Both `Avoid` and `Prefer` are recommended for rules that have acceptable in-place variants. `Avoid` and `Forbidden` may repeat when a rule has distinct counterexamples or bans. Add a `Note` only when the rationale is obscure.

## Convention: Verbatim Index Entry

**Summary:** When the source summary is up to 200 characters, copy it verbatim into the index entry.

**Required:**

```md
- **No Any Type** – Never use `any` - use `unknown` instead. If that doesn't work, stop! to replan types.
```

## Convention: Condensed Index Entry

**Summary:** When a source summary exceeds 200 characters, condense it only enough to fit, keeping its condition, outcome, and exceptions.

**Avoid:**

```md
- **Function Extraction** – Every top-level reusable function is defined in its own file.
```

**Prefer:**

```md
- **Function Extraction** – Every top-level reusable function is defined in its own file, in `./helpers/` or another module; private ones go in `./private/`. Closure functions and shebang or side-effect scripts are excluded.
```
