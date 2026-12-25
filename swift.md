# Swift Code Style

Drop this file in a project (e.g. `STYLE.md` or `doc/style.md`) and tell your LLM to follow it.
This ports a language-agnostic style to Swift's idioms.
**Target language version:** Swift 6.2 — most recent stable at time of writing.

## 1. Documentation

- Document every file, type, and public function with `///` doc comments, valid for DocC/Swift-DocC, including `- Parameters:`, `- Returns:`, `- Throws:`.
- File doc: responsibility + invariants. Type doc: meaning + valid states. Function doc: purpose + contract — parameters, return value, thrown errors, side effects.
- Inline comments only for essential *why*. Never leave stale doc comments or commented-out code.

```swift
/// Order pricing.
/// - Invariant: every total is an integer number of cents, never a Double.

/// Applies a percentage discount to a total.
/// - Parameters:
///   - totalCents: Non-negative amount in cents.
///   - discountPercent: Value within 0...100.
/// - Returns: The discounted amount in cents, never negative.
/// - Throws: `PricingError.invalidDiscount` if discountPercent is outside 0...100.
func applyDiscount(totalCents: Int, discountPercent: Int) throws -> Int {
    guard (0...100).contains(discountPercent) else {
        throw PricingError.invalidDiscount(discountPercent)
    }
    return totalCents * (100 - discountPercent) / 100
}
```

## 2. Decomposition and naming

- Split procedures into small `private` functions named after the step they perform, even if used once. Keep the public API minimal (`internal` by default, `public` only for framework surfaces).
- One responsibility per function; intention-revealing camelCase names; no unnecessary abbreviations.
- Never exceed two levels of nesting. Extract a function, use guard clauses / early returns, `switch`, or a collection pipeline (`map`/`filter`/`reduce`).

```swift
private func parseRawItems(_ raw: String) throws -> [RawItem] { /* ... */ }
private func validateItems(_ items: [RawItem]) -> [Item] { /* ... */ }
private func deduplicate(_ items: [Item]) -> [Item] { /* ... */ }

func loadItems(_ raw: String) throws -> [Item] {
    try deduplicate(validateItems(parseRawItems(raw)))
}
```

## 3. Functional style

- Prefer value types (`struct`, `let`, `enum`) and declarative pipelines: `map`, `filter`, `reduce`, `flatMap`, `compactMap`.
- Transform collections instead of building them with `for` + `var` accumulation.
- Use a plain `for` loop when genuinely clearer (early exit). Readability beats avoiding loops.

```swift
let adultNames = people.filter { $0.age >= 18 }.map(\.name)
let total = order.items.reduce(0) { $0 + $1.price * $1.quantity }
```

## 4. Branching

- Branch on enums with an exhaustive `switch` — Swift makes a non-exhaustive switch a compile error. Never use if/else chains on an enum.
- Avoid `default:` arms that silently hide internal states. At external boundaries, parse unknown values explicitly (a `init?(rawValue:)` that returns nil, or a throwing parser) — never silently map invalid input to a default.

```swift
enum Status: String {
    case pending, shipped, delivered
}

func describe(_ status: Status) -> String {
    switch status {
    case .pending: return "waiting to ship"
    case .shipped: return "on the way"
    case .delivered: return "arrived"
    } // exhaustive: adding a case breaks compilation here
}
```

## 5. Finite states and data boundaries

- Represent closed sets as `enum` (with associated values for state-carrying variants). Never free-form strings/ints or boolean clusters for state.
- Parse and validate external data at the boundary (Codable DTOs + a throwing `toDomain()`, or `init?(rawValue:)`), then pass typed values inward. Preserve the wire format at the edge: keep raw DTOs for decoding, map to domain enums inside.
- Make invalid states unrepresentable: failable initializers that validate, `Codable` DTOs distinct from domain types.

```swift
struct WireOrderStatus: Decodable { let status: String } // wire format, do not change

extension Status {
    init(wire: WireOrderStatus) throws {
        guard let s = Status(rawValue: wire.status) else {
            throw DecodingError.dataCorrupted(.init(codingPath: [], debugDescription: "unknown status \(wire.status)"))
        }
        self = s
    }
}
```

## 6. Object-oriented style: composition over inheritance

The modern Swift style is **protocols + composition over inheritance** — protocols with default implementations are Swift's traits.

- Prefer `struct` + `enum` (value semantics) and compose behavior with protocols and protocol extensions. Use classes only when reference semantics are required, and then prefer "has a": inject collaborators, keep inheritance to one level.
- If a type uses protocol-oriented design, list the design patterns you applied (Strategy, Factory, Repository, Observer, ...) in the file's top `///` header comment.

```swift
/// Patterns used: Strategy, Dependency Injection.
struct HttpClient {
    let retry: RetryPolicy // composed, not inherited
}

protocol RetryPolicy {
    func beforeRetry(attempt: Int)
}

extension RetryPolicy {
    func beforeRetry(attempt: Int) { // default implementation, like a trait
        Thread.sleep(forTimeInterval: TimeInterval(1 << attempt))
    }
}
```
