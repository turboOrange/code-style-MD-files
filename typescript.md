# TypeScript Code Style

Drop this file in a project (e.g. `STYLE.md` or `doc/style.md`) and tell your LLM to follow it.
This ports a language-agnostic style to TypeScript's idioms.
**Target language version:** TypeScript 5.9 — most recent stable at time of writing.

## 1. Documentation

- Document every exported module, type, and function with TSDoc/JSDoc (`/** ... */`) so TypeDoc or VS Code hover stays valid.
- File/module doc: responsibility + invariants. Type doc: meaning + valid states. Function doc: purpose + contract — `@param`, `@returns`, `@throws`, side effects.
- Inline comments only for essential *why*. Never leave stale doc comments or commented-out code.

```ts
/**
 * Order pricing module.
 * Invariant: every total is an integer number of cents, never a float.
 */

/** Apply a percentage discount to a total. */
export function applyDiscount(totalCents: number, discountPercent: number): number {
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

- Split procedures into small module-local functions named after the step they perform, even if used once. Export only what is part of the public API.
- One responsibility per function; intention-revealing names (`camelCase` for functions/variables, `PascalCase` for types); no unnecessary abbreviations.
- Never exceed two levels of conditional/loop nesting. Extract a function, use guard clauses / early returns, or a collection pipeline (`map`/`filter`/`reduce`).

```ts
function parseRawItems(raw: string): RawItem[] { /* ... */ }
function validateItems(items: RawItem[]): Item[] { /* ... */ }
function deduplicate(items: Item[]): Item[] { /* ... */ }

export function loadItems(raw: string): Item[] {
  return deduplicate(validateItems(parseRawItems(raw)));
}
```

## 3. Functional style

- Prefer immutable values: `readonly` arrays/objects, `as const`, `ReadonlyArray<T>`, never reassign parameters.
- Prefer declarative collection transforms (`map`, `filter`, `reduce`, `flatMap`) over manual loops that build arrays.
- Use a plain loop when genuinely clearer (early exit, complex accumulation). Readability beats avoiding loops.

```ts
const adultNames: string[] = people.filter((p) => p.age >= 18).map((p) => p.name);
const total = order.items.reduce((sum, item) => sum + item.price * item.quantity, 0);
```

## 4. Branching

- Branch on discriminants with an exhaustive `switch` over a discriminated union, never if/else chains.
- Make exhaustiveness compile-time checked: in the `default` case, call a `assertNever(value)` helper so adding a new variant is a compile error until every branch is updated.
- Avoid wildcard branches that silently hide states. At external boundaries, explicitly parse/reject/map unknown values (e.g. with zod or a type guard). Never silently convert invalid input into a default.

```ts
type Status = "pending" | "shipped" | "delivered";

function assertNever(value: never): never {
  throw new Error(`Unhandled value: ${JSON.stringify(value)}`);
}

function describe(status: Status): string {
  switch (status) {
    case "pending": return "waiting to ship";
    case "shipped": return "on the way";
    case "delivered": return "arrived";
    default: return assertNever(status);
  }
}
```

## 5. Finite states and data boundaries

- Represent closed sets as discriminated unions (`type Order = { kind: "cart"; ... } | { kind: "paid"; ... }`), string-literal unions, or `enum`. Never free-form strings/ints for internal state.
- Never encode one state as independent booleans; use a single discriminated field.
- Parse and validate external data at the boundary (zod, io-ts, or hand-written type guards), then pass typed values through the internals. Preserve the wire format: keep the raw schema at the edge, map to domain types inside.
- Make invalid states unrepresentable: `satisfies`, `as const`, branded types (`type Cents = number & { __brand: "cents" }`).

```ts
import { z } from "zod";

const WireStatus = z.enum(["pending", "shipped", "delivered"]); // wire format, do not change
const parseStatus = (raw: unknown): Status => WireStatus.parse(raw); // rejects unknown values
```

## 6. Object-oriented style: composition over inheritance

TypeScript classes support inheritance, but the modern style is **composition over inheritance** — the trait-like way: assemble behavior from small units.

- Prefer "has a" over "is a": classes hold collaborators injected via the constructor.
- Share behavior with interfaces + small mixin functions, or plain functions over classes. Keep inheritance shallow (max one level) and only for true domain hierarchies.
- Prefer `interface` over `class` for describing shapes; use classes only when there is behavior + state.
- If a file uses OOP, list the design patterns you applied (Strategy, Factory, Repository, Observer, ...) in the file's top header comment.

```ts
/**
 * Patterns used: Strategy, Dependency Injection.
 */
interface RetryPolicy {
  beforeRetry(attempt: number): void;
}

class SleepBackoff implements RetryPolicy {
  beforeRetry(attempt: number): void {
    // busy-wait is forbidden; use timers in real code
  }
}

class HttpClient {
  constructor(private readonly retry: RetryPolicy) {}
}
```
