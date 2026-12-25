# Kotlin Code Style

Drop this file in a project (e.g. `STYLE.md` or `doc/style.md`) and tell your LLM to follow it.
This ports a language-agnostic style to Kotlin's idioms.
**Target language version:** Kotlin 2.2 — most recent stable at time of writing.

## 1. Documentation

- Document every file, class, and public function with KDoc (`/** ... */`), valid for Dokka, including `@param`, `@return`, `@throws`, and links.
- File doc (top of file): responsibility + invariants. Class doc: meaning + valid states. Function doc: purpose + contract — params, return, throws, side effects.
- Inline comments only for essential *why*. Never leave stale KDoc or commented-out code.

```kotlin
/**
 * Order pricing.
 * Invariant: every total is an integer number of cents, never a Double.
 */

/**
 * Applies a percentage discount to a total.
 * @param totalCents non-negative amount in cents
 * @param discountPercent value within 0-100
 * @return the discounted amount in cents, never negative
 * @throws IllegalArgumentException if discountPercent is outside 0-100
 */
fun applyDiscount(totalCents: Long, discountPercent: Int): Long {
    require(discountPercent in 0..100) { "discountPercent must be within 0-100" }
    return totalCents * (100 - discountPercent) / 100
}
```

## 2. Decomposition and naming

- Split procedures into small private functions named after the step they perform, even if used once. Keep the public API minimal (default `public`, use `private`/`internal` aggressively).
- One responsibility per function; intention-revealing camelCase names; no unnecessary abbreviations.
- Never exceed two levels of nesting. Extract a function, use guard clauses / early returns (`require`/`check` or `return`), an exhaustive `when`, or a collection pipeline.

```kotlin
private fun parseRawItems(raw: String): List<RawItem> = /* ... */
private fun validateItems(items: List<RawItem>): List<Item> = /* ... */
private fun deduplicate(items: List<Item>): List<Item> = /* ... */

fun loadItems(raw: String): List<Item> =
    deduplicate(validateItems(parseRawItems(raw)))
```

## 3. Functional style

- Prefer immutable values (`val`, immutable collections `List`/`Map`/`Set`, `data class`) and declarative pipelines: `map`, `filter`, `fold`, `reduce`.
- Transform collections instead of building them with `for` + `mutableListOf`.
- Use a plain `for` loop when genuinely clearer (early exit via `return`/`break`, multiple accumulators). Readability beats avoiding loops.

```kotlin
val adultNames = people.filter { it.age >= 18 }.map { it.name }
val total = order.items.fold(0L) { sum, item -> sum + item.price * item.quantity }
```

## 4. Branching

- Branch on sealed types/enums with an exhaustive `when` expression — Kotlin makes a missing branch a compile error when used as an expression. Never use if/else chains on a sealed type.
- Do not add a silent `else` that hides internal states. At external boundaries, parse unknown values explicitly and throw on unknown input; never silently default.

```kotlin
sealed interface Status
object Pending : Status
object Shipped : Status
object Delivered : Status

fun describe(status: Status): String = when (status) {
    Pending -> "waiting to ship"
    Shipped -> "on the way"
    Delivered -> "arrived"
} // exhaustive: adding a subclass is a compile error here
```

## 5. Finite states and data boundaries

- Represent closed sets as `sealed interface`/`sealed class` or `enum class`. Never free-form strings/ints or boolean clusters for state.
- Parse and validate external data at the boundary (kotlinx.serialization DTOs + a `toDomain()` mapper, or explicit `parse` functions), then pass typed values inward. Preserve the wire format at the edge.
- Make invalid states unrepresentable: `data class` with `init { require(...) }` validation, sealed hierarchies, non-null types by default.

```kotlin
@Serializable
data class WireOrderStatus(val status: String) // wire format, do not change

fun parseStatus(raw: String): Status = when (raw) {
    "pending" -> Pending
    "shipped" -> Shipped
    "delivered" -> Delivered
    else -> throw IllegalArgumentException("unknown status: $raw")
}
```

## 6. Object-oriented style: composition over inheritance

The modern Kotlin style is **composition over inheritance** — the trait-like way: interfaces with default implementations + delegation (`by`).

- Prefer "has a" over "is a": classes hold collaborators via constructor injection; use `interface ... by delegate` to compose behavior.
- Keep inheritance to sealed hierarchies of data, not behavior. Prefer interfaces with default methods for shared behavior.
- If a class uses OOP patterns, list them in the file's top KDoc header (e.g. "Patterns used: Strategy, Repository").

```kotlin
/**
 * Patterns used: Strategy, Dependency Injection.
 */
class HttpClient(private val retry: RetryPolicy)

interface RetryPolicy {
    fun beforeRetry(attempt: Int) {
        Thread.sleep(1000L shl attempt)
    }
}
```
