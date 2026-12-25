# Scala Code Style

Drop this file in a project (e.g. `STYLE.md` or `doc/style.md`) and tell your LLM to follow it.
This ports a language-agnostic style to Scala 3's idioms.
**Target language version:** Scala 3.7 (LTS) — most recent stable at time of writing.

## 1. Documentation

- Document every file/package, type, and public method with Scaladoc (`/** ... */`), valid for the Scala 3 doc generator, including `@param`, `@return`, `@throws`.
- File/package doc: responsibility + invariants. Type doc: meaning + valid states. Method doc: purpose + contract — params, return, exceptions, side effects.
- Inline comments only for essential *why*. Never leave stale doc comments or commented-out code.

```scala
/** Order pricing.
  * Invariant: every total is an integer number of cents, never a Double.
  */

/** Applies a percentage discount to a total.
  * @param totalCents non-negative amount in cents
  * @param discountPercent value within 0 to 100
  * @return the discounted amount in cents, never negative
  * @throws IllegalArgumentException if discountPercent is outside 0 to 100
  */
def applyDiscount(totalCents: Long, discountPercent: Int): Long =
  if discountPercent < 0 || discountPercent > 100 then
    throw IllegalArgumentException("discountPercent must be within 0-100")
  else totalCents * (100 - discountPercent) / 100
```

## 2. Decomposition and naming

- Split procedures into small `private` functions named after the step they perform, even if used once. Keep the public API minimal (`private`/`private[package]` by default).
- One responsibility per function; intention-revealing camelCase names; no unnecessary abbreviations.
- Never exceed two levels of nesting. Extract a function, use guard clauses / early returns, exhaustive `match`, or a collection pipeline (`map`/`filter`/`foldLeft`).

```scala
private def parseRawItems(raw: String): List[RawItem] = ???
private def validateItems(items: List[RawItem]): List[Item] = ???
private def deduplicate(items: List[Item]): List[Item] = ???

def loadItems(raw: String): List[Item] =
  deduplicate(validateItems(parseRawItems(raw)))
```

## 3. Functional style

- Prefer immutable values (`val`, immutable `List`/`Vector`/`Map`, `case class`) and declarative operations: `map`, `filter`, `foldLeft`, `reduce`, `flatMap`, for-comprehensions.
- Transform collections instead of building them with loops and `var`.
- Use a plain loop/recursion when genuinely clearer. Readability beats avoiding loops.

```scala
val adultNames = people.filter(_.age >= 18).map(_.name)
val total = order.items.foldLeft(0L)(_ + _.price * _.quantity)
```

## 4. Branching

- Branch on ADTs with an exhaustive `match` — Scala 3 makes a non-exhaustive match a compile error (with `-Werror` or default exhaustivity warnings). Never use if/else chains on a sealed hierarchy.
- Do not add a wildcard `case _` that silently hides internal states. At external boundaries, parse unknown values explicitly (a `fromWire` that throws / returns `Either`). Never silently default invalid input.

```scala
enum Status:
  case Pending, Shipped, Delivered

import Status.*

def describe(status: Status): String = status match
  case Pending   => "waiting to ship"
  case Shipped   => "on the way"
  case Delivered => "arrived"
// exhaustive: adding a case breaks compilation here
```

## 5. Finite states and data boundaries

- Represent closed sets as `enum` or `sealed trait` + `case class`/`case object` ADTs. Never free-form strings/ints for state, and never boolean clusters for one state.
- Parse and validate external data at the boundary (JSON codecs into DTO case classes + a `toDomain: Either[Error, T]`), then pass typed values inward. Preserve the wire format at the edge.
- Make invalid states unrepresentable: sealed hierarchies, opaque types (`opaque type Cents = Long`) for domain values.

```scala
enum Status derives CanEqual:
  case Pending, Shipped, Delivered

object Status:
  def fromWire(raw: String): Either[String, Status] = raw match
    case "pending"   => Right(Pending)
    case "shipped"   => Right(Shipped)
    case "delivered" => Right(Delivered)
    case other       => Left(s"unknown status: $other")
```

## 6. Object-oriented style: composition over inheritance

The modern Scala style is **composition over inheritance** — `trait`s with concrete methods are Scala's native traits.

- Prefer "has a" over "is a": classes take collaborators as constructor parameters. Mix in small single-purpose `trait`s (`with Logging with Retrying`) instead of deep class hierarchies.
- Keep inheritance for sealed ADTs only; behavior comes from traits and extension methods (`extension (x: T)`).
- If a class uses OOP patterns, list them in the file's top Scaladoc header (e.g. "Patterns used: Strategy, Repository").

```scala
/** Patterns used: Strategy, Dependency Injection. */
final class HttpClient(retry: RetryPolicy): // composed collaborator
  def get(url: String): String = ???

trait RetryPolicy: // the "trait"
  def beforeRetry(attempt: Int): Unit =
    Thread.sleep(1000L << attempt)
```
