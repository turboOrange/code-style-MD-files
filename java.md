# Java Code Style

Drop this file in a project (e.g. `STYLE.md` or `doc/style.md`) and tell your LLM to follow it.
This ports a language-agnostic style to Java's idioms (Java 21+).
**Target language version:** Java 25 (LTS) — most recent stable at time of writing.

## 1. Documentation

- Document every package, class, and public method with Javadoc (`/** ... */`), valid for `javadoc` including `{@link}` references.
- Package/class doc: responsibility + invariants. Type doc: meaning + valid states. Method doc: purpose + contract — `@param`, `@return`, `@throws`, side effects.
- Inline comments only for essential *why*. Never leave stale Javadoc or commented-out code.

```java
/**
 * Order pricing.
 * Invariant: every total is an integer number of cents, never a double.
 */
public final class Pricing {

    /**
     * Applies a percentage discount to a total.
     *
     * @param totalCents       non-negative amount in cents
     * @param discountPercent  value within 0-100
     * @return the discounted amount in cents, never negative
     * @throws IllegalArgumentException if discountPercent is outside 0-100
     */
    public long applyDiscount(long totalCents, int discountPercent) {
        if (discountPercent < 0 || discountPercent > 100) {
            throw new IllegalArgumentException("discountPercent must be within 0-100");
        }
        return totalCents * (100 - discountPercent) / 100;
    }
}
```

## 2. Decomposition and naming

- Split procedures into small `private` methods named after the step they perform, even if used once. Keep the public API minimal (package-private where possible).
- One responsibility per method; intention-revealing camelCase names; no unnecessary abbreviations.
- Never exceed two levels of nesting. Extract a private method, use guard clauses / early returns, pattern matching, or streams.

```java
private List<RawItem> parseRawItems(String raw) { /* ... */ }
private List<Item> validateItems(List<RawItem> items) { /* ... */ }
private List<Item> deduplicate(List<Item> items) { /* ... */ }

public List<Item> loadItems(String raw) {
    return deduplicate(validateItems(parseRawItems(raw)));
}
```

## 3. Functional style

- Prefer immutable values: `final` locals, `List.of(...)`, records, `Optional`, streams — never mutate method parameters.
- Prefer declarative streams (`map`, `filter`, `reduce`) over manual loops that build collections.
- Use a plain loop when genuinely clearer (early exit, multiple accumulators). Readability beats avoiding loops.

```java
List<String> adultNames = people.stream()
        .filter(p -> p.age() >= 18)
        .map(Person::name)
        .toList();
long total = order.items().stream().mapToLong(i -> i.price() * i.quantity()).sum();
```

## 4. Branching

- Branch on enums/sealed types with an exhaustive pattern-matching `switch` (Java 21+), never if/else chains. Omitting a case is a compile error; do not add a silent `default`.
- At external boundaries, parse unknown values explicitly (`Status.fromWire(String)` throwing on unknown). Never silently convert invalid input into a default.

```java
public enum Status { PENDING, SHIPPED, DELIVERED }

public String describe(Status status) {
    return switch (status) {
        case PENDING -> "waiting to ship";
        case SHIPPED -> "on the way";
        case DELIVERED -> "arrived";
    }; // exhaustive: adding a variant breaks compilation here
}
```

## 5. Finite states and data boundaries

- Represent closed sets as `enum` or `sealed interface` with records. Never free-form strings/ints or boolean clusters for state.
- Parse and validate external data at the boundary (e.g. in a `fromDto` factory or Jackson deserializer), pass typed values inward. Preserve the wire format: DTOs at the edge, domain types inside.
- Make invalid states unrepresentable: records with compact constructors that validate, sealed hierarchies.

```java
public sealed interface OrderStatus permits Pending, Shipped, Delivered {}
public record Pending() implements OrderStatus {}
public record Shipped() implements OrderStatus {}
public record Delivered() implements OrderStatus {}

static OrderStatus parseStatus(String raw) {
    return switch (raw) {
        case "pending" -> new Pending();
        case "shipped" -> new Shipped();
        case "delivered" -> new Delivered();
        default -> throw new IllegalArgumentException("unknown status: " + raw);
    };
}
```

## 6. Object-oriented style: composition over inheritance

The modern Java style is **composition over inheritance** — the trait-like way: interfaces with `default` methods + injected collaborators.

- Prefer "has a" over "is a": classes hold collaborators via constructor injection. Keep inheritance shallow (one level) and only for real domain hierarchies; prefer `sealed` hierarchies.
- Share behavior with interfaces (default methods) and `record`s, not deep abstract classes.
- If a class uses OOP patterns, list them in the class Javadoc header (e.g. "Patterns used: Strategy, Repository").

```java
/**
 * Patterns used: Strategy, Dependency Injection.
 */
public final class HttpClient {
    private final RetryPolicy retry;

    public HttpClient(RetryPolicy retry) {
        this.retry = retry;
    }
}

public interface RetryPolicy {
    default void beforeRetry(int attempt) {
        Thread.sleep(Duration.ofSeconds(1L << attempt));
    }
}
```
