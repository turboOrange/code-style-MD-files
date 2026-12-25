# Dart Code Style

Drop this file in a project (e.g. `STYLE.md` or `doc/style.md`) and tell your LLM to follow it.
This ports a language-agnostic style to Dart's idioms (Dart 3+).
**Target language version:** Dart 3.9 — most recent stable at time of writing.

## 1. Documentation

- Document every library, class, and public function with `///` doc comments, valid for `dart doc`, including `[references]` and `@param`-style prose.
- Library doc (top of file or `doc/` comment): responsibility + invariants. Type doc: meaning + valid states. Function doc: purpose + contract — parameters, return value, throws, side effects.
- Inline comments only for essential *why*. Never leave stale doc comments or commented-out code.

```dart
/// Order pricing.
/// Invariant: every total is an integer number of cents, never a double.

/// Applies a percentage discount to a total.
///
/// [totalCents] must be non-negative. [discountPercent] must be within 0-100.
/// Returns the discounted amount in cents, never negative.
/// Throws [ArgumentError] if discountPercent is outside 0-100.
int applyDiscount(int totalCents, int discountPercent) {
  if (discountPercent < 0 || discountPercent > 100) {
    throw ArgumentError('discountPercent must be within 0-100');
  }
  return (totalCents * (100 - discountPercent)) ~/ 100;
}
```

## 2. Decomposition and naming

- Split procedures into small private functions (`_prefixed`, library-private) named after the step they perform, even if used once. Keep the public API minimal.
- One responsibility per function; intention-revealing camelCase names; no unnecessary abbreviations.
- Never exceed two levels of nesting. Extract a function, use guard clauses / early returns, pattern matching, or a collection pipeline (`map`/`where`/`fold`).

```dart
List<RawItem> _parseRawItems(String raw) => /* ... */;
List<Item> _validateItems(List<RawItem> items) => /* ... */;
List<Item> _deduplicate(List<Item> items) => /* ... */;

List<Item> loadItems(String raw) =>
    _deduplicate(_validateItems(_parseRawItems(raw)));
```

## 3. Functional style

- Prefer immutable values (`final`/`const`, `UnmodifiableListView` for exposed collections) and declarative collection methods: `map`, `where`, `expand`, `fold`.
- Transform collections instead of building them with `for` + `add`.
- Use a plain `for` loop when genuinely clearer (early exit). Readability beats avoiding loops.

```dart
final adultNames = people.where((p) => p.age >= 18).map((p) => p.name).toList();
final total = order.items.fold<int>(0, (sum, i) => sum + i.price * i.quantity);
```

## 4. Branching

- Branch on sealed classes/enums with an exhaustive `switch` expression (Dart 3+ pattern matching), never if/else chains. A missing case is a compile error; do not add a silent `default`.
- At external boundaries, parse unknown values explicitly (`Status.fromWire` throwing on unknown). Never silently map invalid input to a default.

```dart
sealed class Status {
  const Status();
}
final class Pending extends Status { const Pending(); }
final class Shipped extends Status { const Shipped(); }
final class Delivered extends Status { const Delivered(); }

String describe(Status status) => switch (status) {
  Pending() => 'waiting to ship',
  Shipped() => 'on the way',
  Delivered() => 'arrived',
}; // exhaustive: adding a subclass breaks compilation here
```

## 5. Finite states and data boundaries

- Represent closed sets as `sealed class` hierarchies or `enum`. Never free-form strings/ints for internal state, and never boolean clusters for one state — one status field.
- Parse and validate external data at the boundary (from JSON maps into typed factories that throw on unknown values), then pass typed values inward. Preserve the wire format at the edge: raw maps for JSON, domain types inside.
- Make invalid states unrepresentable: `sealed` hierarchies, `final` classes with validating constructors, non-nullable types by default.

```dart
sealed class Status { const Status(); }
// ... Pending, Shipped, Delivered

Status statusFromWire(String raw) => switch (raw) {
  'pending' => const Pending(),
  'shipped' => const Shipped(),
  'delivered' => const Delivered(),
  _ => throw FormatException('unknown status: $raw'),
};
```

## 6. Object-oriented style: composition over inheritance

The modern Dart style is **composition over inheritance** — the trait-like way: `extension` methods + `mixin` + injected collaborators.

- Prefer "has a" over "is a": classes hold collaborators via constructor. Reuse behavior with `mixin` (Dart's traits) and `extension` methods, not deep class hierarchies.
- Keep inheritance shallow; prefer `final` classes and `implements` over `extends`.
- If a class uses OOP patterns, list them in the library's top `///` header comment (e.g. "Patterns used: Strategy, Factory").

```dart
/// Patterns used: Strategy, Dependency Injection.
final class HttpClient {
  HttpClient(this._retry);
  final RetryPolicy _retry; // composed, not inherited
}

mixin RetryPolicy { // the "trait"
  void beforeRetry(int attempt) => Future.delayed(Duration(seconds: 1 << attempt));
}
```
