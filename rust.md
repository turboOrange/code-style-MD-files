# Rust Code Style

Drop this file in a project (e.g. `STYLE.md` or `doc/style.md`) and tell your LLM to follow it.
This ports a language-agnostic style to Rust's idioms.
**Target language version:** Rust 1.90 (2024 edition) — most recent stable at time of writing.

## 1. Documentation

- Document every crate module, public type, and public function with `///` doc comments (and `//!` for the crate/module root). Keep them valid for `rustdoc`, including intra-doc links.
- Module doc: responsibility + invariants. Type doc: meaning + valid states. Function doc: purpose + contract — `# Arguments`, `# Returns`, `# Errors`, panics and side effects.
- Inline comments only for essential *why* (unsafe invariants, performance constraints, workarounds). Use `// SAFETY:` for unsafe blocks. Never leave stale docs or commented-out code.

```rust
//! Order pricing module.
//!
//! Invariant: every total is computed in integer cents, never floats.

/// Apply a percentage discount to a total.
///
/// # Errors
/// Returns [`PricingError::InvalidDiscount`] if `discount_percent` is outside 0..=100.
pub fn apply_discount(total_cents: u64, discount_percent: u8) -> Result<u64, PricingError> {
    if discount_percent > 100 {
        return Err(PricingError::InvalidDiscount(discount_percent));
    }
    Ok(total_cents * (100 - discount_percent as u64) / 100)
}
```

## 2. Decomposition and naming

- Split procedures into small private functions named after the step they perform, even if used once. Keep the public API minimal (`pub` only at the module boundary, `pub(crate)` where needed).
- One responsibility per function; `snake_case` intention-revealing names, no unnecessary abbreviations.
- Never exceed two levels of nesting. Extract a function, use guard clauses / early returns with `?` or `return`, `match`, or iterator pipelines.

```rust
fn parse_raw_items(raw: &str) -> Result<Vec<RawItem>, ParseError> { /* ... */ }
fn validate_items(items: Vec<RawItem>) -> Vec<Item> { /* ... */ }
fn deduplicate(items: Vec<Item>) -> Vec<Item> { /* ... */ }

pub fn load_items(raw: &str) -> Result<Vec<Item>, ParseError> {
    let raw_items = parse_raw_items(raw)?;
    Ok(deduplicate(validate_items(raw_items)))
}
```

## 3. Functional style

- Prefer immutable values (`let`, no `mut` unless needed) and declarative iterator pipelines: `.map()`, `.filter()`, `.fold()` / `.try_fold()`, `.collect()`.
- Transform collections with iterators instead of `for` loops that push into a `mut Vec`.
- Use a plain `for` loop when genuinely clearer (early exit with `break` carrying a value, multiple accumulators). Correctness and readability beat avoiding loops.

```rust
let adult_names: Vec<&str> = people.iter().filter(|p| p.age >= 18).map(|p| p.name.as_str()).collect();
let total: u64 = order.items.iter().map(|i| i.price * i.quantity).sum();
```

## 4. Branching

- Branch on enums/variants with an exhaustive `match` — Rust makes it a compile error to miss a variant. Never use if/else chains on an enum.
- Avoid `_ =>` wildcard arms when they would silently hide an internal state; handle each variant explicitly. At external boundaries, parse unknown values explicitly with `TryFrom`/`FromStr` and reject errors — never map invalid input to a default.

```rust
#[derive(Debug)]
pub enum Status {
    Pending,
    Shipped,
    Delivered,
}

pub fn describe(status: &Status) -> &'static str {
    match status {
        Status::Pending => "waiting to ship",
        Status::Shipped => "on the way",
        Status::Delivered => "arrived",
    } // no wildcard: adding a variant is a compile error here
}
```

## 5. Finite states and data boundaries

- Represent closed sets as `enum`s. Never free-form strings, integers, or boolean clusters for state.
- Parse and validate external data at the boundary with `serde` + `TryFrom`/`FromStr`, then pass typed values inward. Preserve the wire format: keep the raw serde struct at the edge, convert to the domain enum inside.
- Make invalid states unrepresentable: non-exhaustive invariants via private fields + constructors, `#[non_exhaustive]` on public enums, newtypes for domain values.

```rust
#[derive(serde::Deserialize)]
struct WireStatus(String); // wire format preserved at the edge

impl TryFrom<WireStatus> for Status {
    type Error = UnknownStatus;
    fn try_from(wire: WireStatus) -> Result<Self, Self::Error> {
        match wire.0.as_str() {
            "pending" => Ok(Status::Pending),
            "shipped" => Ok(Status::Shipped),
            "delivered" => Ok(Status::Delivered),
            other => Err(UnknownStatus(other.to_string())),
        }
    }
}
```

## 6. Object-oriented style: composition over inheritance

Rust has no inheritance — its idiomatic "trait-like" style is **traits + composition**, which is exactly the modern OOP you want.

- Build behavior by composing `trait`s (static dispatch with generics, dynamic with `dyn Trait`) and by holding collaborators as struct fields. "Has a" over "is a".
- Prefer small traits with one capability; provide default method implementations in the trait.
- If a module uses trait-based OOP, list the design patterns you applied (Strategy, Builder, Repository, Adapter, ...) in the module's `//!` header doc.

```rust
//! HTTP client module. Patterns used: Strategy, Dependency Injection.

pub trait RetryPolicy {
    fn before_retry(&self, attempt: u32);
}

pub struct SleepBackoff;
impl RetryPolicy for SleepBackoff {
    fn before_retry(&self, attempt: u32) {
        std::thread::sleep(std::time::Duration::from_secs(2u64.pow(attempt)));
    }
}

pub struct HttpClient<P: RetryPolicy> {
    retry: P, // composed, not inherited
}
```
