# C# Code Style

Drop this file in a project (e.g. `STYLE.md` or `doc/style.md`) and tell your LLM to follow it.
This ports a language-agnostic style to C#'s idioms (.NET 8+).
**Target language version:** C# 14 (.NET 10) — most recent stable at time of writing.

## 1. Documentation

- Document every file, type, and public member with XML doc comments (`/// <summary>...`), valid for Sandcastle/Sandcastle-style doc generators, including `<see cref="..."/>` links.
- File/class doc: responsibility + invariants. Type doc: meaning + valid states. Method doc: purpose + contract — `<param>`, `<returns>`, `<exception>`, side effects.
- Inline comments only for essential *why*. Never leave stale XML docs or commented-out code.

```csharp
/// <summary>
/// Order pricing.
/// Invariant: every total is an integer number of cents, never a double.
/// </summary>
public static class Pricing
{
    /// <summary>Applies a percentage discount to a total in cents.</summary>
    /// <param name="totalCents">Non-negative amount in cents.</param>
    /// <param name="discountPercent">Value within 0-100.</param>
    /// <returns>The discounted amount in cents, never negative.</returns>
    /// <exception cref="ArgumentOutOfRangeException">If discountPercent is outside 0-100.</exception>
    public static long ApplyDiscount(long totalCents, int discountPercent)
    {
        if (discountPercent is < 0 or > 100)
            throw new ArgumentOutOfRangeException(nameof(discountPercent), "must be within 0-100");
        return totalCents * (100 - discountPercent) / 100;
    }
}
```

## 2. Decomposition and naming

- Split procedures into small `private static` methods named after the step they perform, even if used once. Keep the public API minimal.
- One responsibility per method; intention-revealing PascalCase/camelCase names; no unnecessary abbreviations.
- Never exceed two levels of nesting. Extract a method, use guard clauses / early returns, pattern matching, or LINQ.

```csharp
private static List<RawItem> ParseRawItems(string raw) { /* ... */ }
private static List<Item> ValidateItems(List<RawItem> items) { /* ... */ }
private static List<Item> Deduplicate(List<Item> items) { /* ... */ }

public static List<Item> LoadItems(string raw) =>
    Deduplicate(ValidateItems(ParseRawItems(raw)));
```

## 3. Functional style

- Prefer immutable values: `readonly` fields, `record` types, `ImmutableArray<T>`/`IReadOnlyList<T>`, `init` accessors; never mutate parameters.
- Prefer declarative LINQ (`Select`, `Where`, `Aggregate`) over manual loops that build lists.
- Use a plain `foreach` when genuinely clearer (early exit via `break`, multiple accumulators). Readability beats avoiding loops.

```csharp
var adultNames = people.Where(p => p.Age >= 18).Select(p => p.Name).ToList();
var total = order.Items.Sum(i => i.Price * i.Quantity);
```

## 4. Branching

- Branch on enums/finite states with an exhaustive `switch` expression or pattern-matching `switch` statement, never if/else chains. Omitting a case is a compile warning/error; do not add a silent `default`.
- At external boundaries, parse unknown values explicitly (`Enum.TryParse` + explicit rejection, or a `TryParse` factory). Never silently map invalid input to a default.

```csharp
public enum Status { Pending, Shipped, Delivered }

public static string Describe(Status status) => status switch
{
    Status.Pending => "waiting to ship",
    Status.Shipped => "on the way",
    Status.Delivered => "arrived",
    _ => throw new ArgumentOutOfRangeException(nameof(status), status, "unknown status"),
};
```

## 5. Finite states and data boundaries

- Represent closed sets as `enum` or `abstract record` hierarchies. Never free-form strings/ints or boolean clusters for state.
- Parse and validate external data at the boundary (System.Text.Json DTOs, `TryParse` factories), pass typed values inward. Preserve the wire format at the edge: DTO records for JSON, domain types inside.
- Make invalid states unrepresentable: records with validating constructors, `sealed` hierarchies, non-nullable reference types (`<Nullable>enable</Nullable>`).

```csharp
public sealed record WireOrderStatus([property: JsonPropertyName("status")] string Status);

public static Status ParseStatus(string raw) => raw switch
{
    "pending" => Status.Pending,
    "shipped" => Status.Shipped,
    "delivered" => Status.Delivered,
    _ => throw new FormatException($"unknown status: {raw}"),
};
```

## 6. Object-oriented style: composition over inheritance

The modern C# style is **composition over inheritance** — the trait-like way: interfaces with default implementations + injected collaborators.

- Prefer "has a" over "is a": classes hold collaborators via constructor injection; mark classes `sealed` by default. Keep inheritance for one level only, and only for real domain hierarchies.
- Share behavior with interface default methods (C# 8+) and extension methods, not abstract base classes.
- If a class uses OOP patterns, list them in the file's top `///` header comment (e.g. "Patterns used: Strategy, Repository").

```csharp
/// <summary>Patterns used: Strategy, Dependency Injection.</summary>
public sealed class HttpClient
{
    private readonly IRetryPolicy _retry;
    public HttpClient(IRetryPolicy retry) => _retry = retry;
}

public interface IRetryPolicy
{
    void BeforeRetry(int attempt) => Thread.Sleep(TimeSpan.FromSeconds(1 << attempt));
}
```
