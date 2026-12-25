# JavaScript Code Style

Drop this file in a project (e.g. `STYLE.md` or `doc/style.md`) and tell your LLM to follow it.
This ports a language-agnostic style to JavaScript's idioms (ES2022+, JSDoc for types, `"use strict"` via ESM).
**Target language version:** ECMAScript 2026 (ES2026) — most recent stable at time of writing.

## 1. Documentation

- Document every module, typedef, and named function with JSDoc (`/** ... */`) so `checkJs` and generated docs stay valid.
- Module header comment: responsibility + invariants. `@typedef` doc: meaning + valid states. Function doc: purpose + contract — `@param`, `@returns`, `@throws`, side effects.
- Inline comments only for essential *why*. Never leave stale JSDoc or commented-out code.

```js
/**
 * Order pricing module.
 * Invariant: every total is an integer number of cents, never a float.
 */

/**
 * Apply a percentage discount to a total.
 * @param {number} totalCents - Non-negative integer amount in cents.
 * @param {number} discountPercent - Integer within 0-100.
 * @returns {number} The discounted amount in cents, never negative.
 * @throws {RangeError} If inputs are out of range.
 */
export function applyDiscount(totalCents, discountPercent) {
  if (!Number.isInteger(totalCents) || totalCents < 0) {
    throw new RangeError("totalCents must be a non-negative integer");
  }
  if (discountPercent < 0 || discountPercent > 100) {
    throw new RangeError("discountPercent must be within 0-100");
  }
  return Math.floor((totalCents * (100 - discountPercent)) / 100);
}
```

## 2. Decomposition and naming

- Split procedures into small module-local functions named after the step they perform, even if used once. Export only the public API.
- One responsibility per function; intention-revealing camelCase names; no unnecessary abbreviations.
- Never exceed two levels of conditional/loop nesting. Extract a function, use guard clauses / early returns, or a pipeline (`map`/`filter`/`reduce`).

```js
function parseRawItems(raw) { /* ... */ }
function validateItems(items) { /* ... */ }
function deduplicate(items) { /* ... */ }

export function loadItems(raw) {
  return deduplicate(validateItems(parseRawItems(raw)));
}
```

## 3. Functional style

- Prefer immutability: `const`, `Object.freeze` for shared constant data, never reassign parameters or mutate inputs.
- Prefer declarative transforms (`map`, `filter`, `reduce`, `flatMap`) over manual loops that push into an array.
- Use a plain loop when genuinely clearer (early exit, side-effecting steps). Readability beats avoiding loops.

```js
const adultNames = people.filter((p) => p.age >= 18).map((p) => p.name);
const total = order.items.reduce((sum, item) => sum + item.price * item.quantity, 0);
```

## 4. Branching

- Branch on a finite status with an exhaustive `switch` over a JSDoc union type, never if/else chains.
- JS has no compile-time exhaustiveness, so make the `default` branch throw (`assertNever`) — that keeps unknown states loud at runtime and visible in tests.
- At external boundaries, explicitly validate/parse unknown values (hand-rolled guards or zod). Never silently convert invalid input into a default.

```js
/**
 * @typedef {"pending"|"shipped"|"delivered"} Status
 * @param {Status} status
 * @returns {string}
 */
export function describe(status) {
  switch (status) {
    case "pending": return "waiting to ship";
    case "shipped": return "on the way";
    case "delivered": return "arrived";
    default:
      throw new Error(`unknown status: ${JSON.stringify(status)}`);
  }
}
```

## 5. Finite states and data boundaries

- Represent closed sets as JSDoc string-literal union types (`@typedef {"a"|"b"|"c"} Kind`) or frozen lookup objects used as enums. Never free-form strings for internal state.
- Never encode one state as independent booleans; use one discriminator field.
- Validate external data at the boundary (type guards or zod), then pass typed values inward. Preserve the wire format at the edge, map to domain shapes inside.

```js
/** @typedef {{ status: "pending"|"shipped"|"delivered" }} WireOrderStatus */

/**
 * @param {unknown} raw
 * @returns {Status}
 */
export function parseStatus(raw) {
  if (typeof raw === "string" && ["pending", "shipped", "delivered"].includes(raw)) {
    return /** @type {Status} */ (raw);
  }
  throw new TypeError(`invalid status: ${JSON.stringify(raw)}`);
}
```

## 6. Object-oriented style: composition over inheritance

The modern JS style is **composition over inheritance** — the trait-like way: mix capabilities in instead of extending deep class trees.

- Prefer plain objects + factory functions over classes. When classes are used, keep inheritance shallow (one level max); prefer "has a": inject collaborators via the constructor.
- Share behavior with mixin functions (`Object.assign` / spread into a class prototype helper) or plain functions, not deep hierarchies.
- If a file uses OOP, list the design patterns you applied (Strategy, Factory, Repository, Observer, ...) in the file's top header comment.

```js
/**
 * Patterns used: Strategy, Dependency Injection.
 */
export function createHttpClient({ retryPolicy }) {
  return {
    retry: retryPolicy,
    async get(url) { /* uses this.retry.beforeRetry(...) */ },
  };
}

/** @param {number} attempt */
export function sleepBackoff(attempt) {
  return new Promise((resolve) => setTimeout(resolve, 2 ** attempt * 1000));
}
```
