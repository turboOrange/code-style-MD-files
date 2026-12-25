# C++ Code Style

Drop this file in a project (e.g. `STYLE.md` or `doc/style.md`) and tell your LLM to follow it.
This ports a language-agnostic style to modern C++ (C++20/23) idioms.
**Target language version:** C++23 — most recent stable at time of writing.

## 1. Documentation

- Document every header file, class, and free function with Doxygen comments (`///` or `/** */`), valid for Doxygen/Breathe, including `@param`, `@return`, `@throws`, `@note` and links.
- File doc: responsibility + invariants. Type doc: meaning + valid states. Function doc: purpose + contract — parameters, return value, exceptions, side effects.
- Inline comments only for essential *why* (invariants, safety, performance). Never leave stale docs or commented-out code.

```cpp
/// @file
/// @brief Order pricing.
/// @invariant Every total is an integer number of cents, never a floating point value.

/// @brief Apply a percentage discount to a total.
/// @param total_cents Non-negative amount in cents.
/// @param discount_percent Value within 0-100.
/// @return The discounted amount in cents, never negative.
/// @throws std::out_of_range If discount_percent is outside 0-100.
[[nodiscard]] int64_t apply_discount(int64_t total_cents, int discount_percent);
```

## 2. Decomposition and naming

- Split procedures into small `static`/anonymous-namespace functions named after the step they perform, even if used once. Keep the public API in headers minimal.
- One responsibility per function; intention-revealing `snake_case` names; no unnecessary abbreviations.
- Never exceed two levels of nesting. Extract a function, use guard clauses / early returns, pattern matching (`std::visit`), or ranges pipelines.

```cpp
namespace {
std::vector<RawItem> parse_raw_items(std::string_view raw) { /* ... */ }
std::vector<Item> validate_items(std::span<const RawItem> items) { /* ... */ }
std::vector<Item> deduplicate(std::span<const Item> items) { /* ... */ }
} // namespace

std::vector<Item> load_items(std::string_view raw) {
    return deduplicate(validate_items(parse_raw_items(raw)));
}
```

## 3. Functional style

- Prefer immutable values (`const`, `constexpr`) and declarative ranges pipelines: `std::views::transform | std::views::filter`, `std::ranges::fold_left` (C++23) or `std::accumulate`.
- Transform collections with ranges instead of manual loops that `push_back` into a vector.
- Use a plain `for` loop when genuinely clearer (early exit, multiple accumulators). Readability beats avoiding loops.

```cpp
auto adult_names = people
    | std::views::filter([](const Person& p) { return p.age >= 18; })
    | std::views::transform([](const Person& p) { return p.name; })
    | std::ranges::to<std::vector<std::string>>(); // C++23
```

## 4. Branching

- Branch on enums/variants with an exhaustive `switch` over `std::variant` + `std::visit`, or `if constexpr` chains on the active alternative — never if/else ladders on a status int. Compile with `-Wswitch` / `-Wswitch-enum` so a new variant is an error.
- Avoid wildcard branches that silently swallow internal states. At external boundaries, parse unknown values explicitly (`std::from_chars`, a `parse_status` returning `std::optional`/expected). Never silently map invalid input to a default.

```cpp
enum class Status { Pending, Shipped, Delivered };

std::string_view describe(Status status) {
    switch (status) { // -Wswitch-enum makes this exhaustive
        case Status::Pending:   return "waiting to ship";
        case Status::Shipped:   return "on the way";
        case Status::Delivered: return "arrived";
    }
    throw std::logic_error("unhandled status"); // no silent default
}
```

## 5. Finite states and data boundaries

- Represent closed sets as `enum class`, or better `std::variant` of structs for state-carrying variants. Never free-form strings/ints or boolean clusters for state.
- Parse and validate external data at the boundary (a `parse` function returning `std::expected<T, Error>` in C++23), pass typed values inward. Preserve the wire format at the edge: raw struct for the wire, domain type inside.
- Make invalid states unrepresentable: private fields + factory functions, `std::variant` instead of nullable flags, `gsl::not_null`.

```cpp
struct WireOrder { std::string status; }; // wire format, do not change

std::expected<Status, std::string> parse_status(std::string_view raw) {
    if (raw == "pending")   return Status::Pending;
    if (raw == "shipped")   return Status::Shipped;
    if (raw == "delivered") return Status::Delivered;
    return std::unexpected(std::format("unknown status: {}", raw));
}
```

## 6. Object-oriented style: composition over inheritance

The modern C++ style is **composition over inheritance** — the trait-like way: concepts + small strategy types.

- Prefer "has a" over "is a": classes hold collaborators as members (injected via constructor). No inheritance beyond one level; no virtual-heavy hierarchies.
- Share behavior with concepts (C++20) constraining small strategy types, or free functions. Polymorphism via `std::variant` + `std::visit` or templates, not deep virtual trees.
- If a class uses OOP patterns, list them in the file's top `/// @file` header comment (e.g. "Patterns used: Strategy, Factory").

```cpp
/// @file
/// @brief HTTP client. Patterns used: Strategy, Dependency Injection.

struct RetryPolicy { // strategy concept: anything with before_retry(attempt)
    void before_retry(int attempt) const { std::this_thread::sleep_for(std::chrono::seconds(1 << attempt)); }
};

class HttpClient {
public:
    explicit HttpClient(RetryPolicy retry) : retry_(std::move(retry)) {} // composed
private:
    RetryPolicy retry_;
};
```
