# Zig Code Style

Drop this file in a project (e.g. `STYLE.md` or `doc/style.md`) and tell your LLM to follow it.
This ports a language-agnostic style to Zig's idioms (0.13+/0.14+).
**Target language version:** Zig 0.15 — most recent stable at time of writing.

## 1. Documentation

- Document every file, type, and function with doc comments (`///` for declarations, `//!` for the file/container), valid for `zig build docs`.
- File doc: responsibility + invariants. Type doc: meaning + valid states. Function doc: purpose + contract — params, return/error type, side effects.
- Inline comments only for essential *why* (invariants, safety, allocator choice). Never leave stale docs or commented-out code.

```zig
//! Order pricing module.
//! Invariant: every total is an integer number of cents, never a float.

/// Apply a percentage discount to a total.
/// `discount_percent` must be within 0-100, else `error.InvalidDiscount`.
pub fn applyDiscount(total_cents: u64, discount_percent: u8) !u64 {
    if (discount_percent > 100) return error.InvalidDiscount;
    return total_cents * (100 - discount_percent) / 100;
}
```

## 2. Decomposition and naming

- Split procedures into small non-`pub` functions named after the step they perform, even if used once. Keep the public API minimal (`pub` only for the module boundary).
- One responsibility per function; intention-revealing snake_case names; no unnecessary abbreviations.
- Never exceed two levels of nesting. Extract a function, use guard clauses / early returns (`if (...) return ...;`), `switch`, or `std` iterator-style pipelines.

```zig
fn parseRawItems(allocator: std.mem.Allocator, raw: []const u8) ![]RawItem { ... }
fn validateItems(items: []const RawItem) []Item { ... }
fn deduplicate(allocator: std.mem.Allocator, items: []const Item) ![]Item { ... }

pub fn loadItems(allocator: std.mem.Allocator, raw: []const u8) ![]Item {
    const raw_items = try parseRawItems(allocator, raw);
    return deduplicate(allocator, validateItems(raw_items));
}
```

## 3. Functional style

- Prefer immutable values (`const`) and declarative transforms: `std.mem.map`-style helpers, `std.ArrayList` comprehensions don't exist — use simple loops with clear intent, or write small `map`/`filter` helpers when the pipeline expresses intent better.
- Transform slices instead of building new lists with manual loops when a helper makes intent clear.
- Use a plain `for`/`while` loop when genuinely clearer (early exit via `break`, error propagation). Correctness and readability beat avoiding loops.

```zig
var adult_names = std.ArrayList([]const u8).init(allocator);
for (people) |p| {
    if (p.age >= 18) try adult_names.append(p.name);
}
```

## 4. Branching

- Branch on enums with an exhaustive `switch` — Zig requires all prongs (or an explicit `else`); a new enum tag is a compile error until handled. Never use if/else chains on an enum.
- Make the `else` prong an explicit `error.UnhandledStatus` — never silently swallow internal states. At external boundaries, parse unknown values explicitly (a `parseStatus` returning `!Status`), never default invalid input.

```zig
pub const Status = enum { pending, shipped, delivered };

pub fn describe(status: Status) []const u8 {
    return switch (status) { // exhaustive: new tag breaks compilation here
        .pending => "waiting to ship",
        .shipped => "on the way",
        .delivered => "arrived",
    };
}

pub fn parseStatus(raw: []const u8) !Status {
    if (std.mem.eql(u8, raw, "pending")) return .pending;
    if (std.mem.eql(u8, raw, "shipped")) return .shipped;
    if (std.mem.eql(u8, raw, "delivered")) return .delivered;
    return error.UnknownStatus;
}
```

## 5. Finite states and data boundaries

- Represent closed sets as `enum` or tagged `union(enum)`. Never free-form strings/ints for state, and never boolean clusters for one state — one `status` field of enum/union type.
- Parse and validate external data at the boundary (a `parse*` function returning an error union), pass typed values inward. Preserve the wire format at the edge: raw strings/JSON at the boundary, domain enums inside.
- Make invalid states unrepresentable: tagged unions, `comptime`-checked enums, validating constructors.

```zig
pub const Status = enum { pending, shipped, delivered };

pub const WireOrder = struct { status: []const u8 }; // wire format, do not change

pub fn statusFromWire(w: WireOrder) !Status {
    return parseStatus(w.status); // error.UnknownStatus on invalid input
}
```

## 6. Object-oriented style: composition over inheritance

Zig has no inheritance or classes. The idiomatic "trait-like" style is **composition of structs** — exactly the modern OOP you want.

- Build types by embedding/composing small structs that each own one capability (`http_client: struct { retry: RetryPolicy, allocator: Allocator }`). "Has a" over "is a".
- Share behavior with generic functions over `anytype` or explicit interface structs (vtable-style: a struct of function pointers), not inheritance.
- If a struct uses composed-object design, list the design patterns you applied (Strategy, Builder, Arena/ArenaAllocator, ...) in the file's `//!` header comment.

```zig
//! HTTP client. Patterns used: Strategy, Dependency Injection.

pub const RetryPolicy = struct {
    before_retry: *const fn (attempt: u32) void, // the "trait" as a function pointer
};

pub const HttpClient = struct {
    retry: RetryPolicy, // composed, not inherited
    allocator: std.mem.Allocator,
};
```
