# PHP Code Style

Drop this file in a project (e.g. `STYLE.md` or `doc/style.md`) and tell your LLM to follow it.
This ports a language-agnostic style to PHP's idioms (PHP 8.3+).
**Target language version:** PHP 8.5 — most recent stable at time of writing.

## 1. Documentation

- Document every file, class, and public method with PHPDoc (`/** ... */`), valid for phpDocumentor/Psalm/PHPStan: `@param`, `@return`, `@throws`.
- File docblock: responsibility + invariants. Class docblock: meaning + valid states. Method docblock: purpose + contract — params, return, exceptions, side effects.
- Inline comments only for essential *why*. Never leave stale docblocks or commented-out code.

```php
<?php
/**
 * Order pricing.
 * Invariant: every total is an integer number of cents, never a float.
 */

/**
 * Applies a percentage discount to a total.
 *
 * @param int $totalCents Non-negative amount in cents.
 * @param int $discountPercent Value within 0-100.
 * @return int The discounted amount in cents, never negative.
 * @throws InvalidArgumentException If discountPercent is outside 0-100.
 */
function applyDiscount(int $totalCents, int $discountPercent): int
{
    if ($discountPercent < 0 || $discountPercent > 100) {
        throw new InvalidArgumentException('discountPercent must be within 0-100');
    }
    return intdiv($totalCents * (100 - $discountPercent), 100);
}
```

## 2. Decomposition and naming

- Split procedures into small private functions/methods named after the step they perform, even if used once. Keep the public API minimal (declare classes `final` by default).
- One responsibility per function; intention-revealing camelCase names; no unnecessary abbreviations.
- Never exceed two levels of nesting. Extract a function, use guard clauses / early returns, `match`, or array pipelines (`array_map`/`array_filter`).

```php
/** @return list<RawItem> */
function parseRawItems(string $raw): array { /* ... */ }
/** @param list<RawItem> $items @return list<Item> */
function validateItems(array $items): array { /* ... */ }
/** @param list<Item> $items @return list<Item> */
function deduplicate(array $items): array { /* ... */ }

/** @return list<Item> */
function loadItems(string $raw): array
{
    return deduplicate(validateItems(parseRawItems($raw)));
}
```

## 3. Functional style

- Prefer immutability: `readonly` properties (PHP 8.1+), `readonly` classes (8.2+), value objects, never mutate parameters.
- Prefer declarative array functions: `array_map`, `array_filter`, `array_reduce` over manual `foreach` that builds arrays.
- Use a plain `foreach` when genuinely clearer (early exit via `break`, multiple accumulators). Readability beats avoiding loops.

```php
$adultNames = array_map(
    fn (Person $p) => $p->name,
    array_filter($people, fn (Person $p) => $p->age >= 18),
);
$total = array_reduce($order->items, fn (int $sum, Item $i) => $sum + $i->price * $i->quantity, 0);
```

## 4. Branching

- Branch on finite states with an exhaustive `match` expression (PHP 8.0+), never if/else chains. `match` has no fallthrough and throws on no-match by default — adding a new enum case becomes a loud `UnhandledMatchError` until handled.
- At external boundaries, parse unknown values explicitly (a `fromString` factory throwing on unknown). Never silently map invalid input to a default.

```php
enum Status: string
{
    case Pending = 'pending';
    case Shipped = 'shipped';
    case Delivered = 'delivered';
}

function describe(Status $status): string
{
    return match ($status) { // exhaustive: new case throws UnhandledMatchError
        Status::Pending => 'waiting to ship',
        Status::Shipped => 'on the way',
        Status::Delivered => 'arrived',
    };
}
```

## 5. Finite states and data boundaries

- Represent closed sets as backed `enum`s. Never free-form strings/ints for internal state, and never boolean clusters for one state — use one enum field.
- Parse and validate external data at the boundary (a `fromArray`/`fromString` factory that throws on unknown values), pass typed values inward. Preserve the wire format at the edge: plain arrays/DTOs for JSON, enums inside.
- Make invalid states unrepresentable: `readonly` value objects with validating constructors, `final` classes.

```php
enum Status: string
{
    case Pending = 'pending';
    case Shipped = 'shipped';
    case Delivered = 'delivered';

    /** Wire format preserved; unknown values are rejected, not defaulted. */
    public static function fromWire(string $raw): self
    {
        return self::tryFrom($raw)
            ?? throw new InvalidArgumentException("unknown status: $raw");
    }
}
```

## 6. Object-oriented style: composition over inheritance

The modern PHP style is **composition over inheritance** — `trait`s are PHP's native trait-like mechanism.

- Prefer "has a" over "is a": final classes holding collaborators via constructor promotion. Reuse behavior with small `trait`s (`use SomeTrait;`), not deep inheritance. Inheritance only one level, for true domain types.
- If a class uses OOP patterns, list them in the file's top docblock (e.g. `Patterns used: Strategy, Repository`).

```php
<?php
/**
 * Patterns used: Strategy, Dependency Injection.
 */
final class HttpClient
{
    public function __construct(private RetryPolicy $retry) {} // composed
}

interface RetryPolicy
{
    public function beforeRetry(int $attempt): void;
}

trait SleepBackoff // the "trait"
{
    public function beforeRetry(int $attempt): void
    {
        usleep(1_000_000 * (2 ** $attempt));
    }
}
```
