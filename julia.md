# Julia Code Style

Drop this file in a project (e.g. `STYLE.md` or `doc/style.md`) and tell your LLM to follow it.
This ports a language-agnostic style to Julia's idioms.
**Target language version:** Julia 1.12 (LTS) — most recent stable at time of writing.

## 1. Documentation

- Document every module, type, and function with docstrings (`""" ... """` directly above the definition), valid for Documenter.jl.
- Module docstring: responsibility + invariants. Type docstring: meaning + valid states. Function docstring: purpose + contract — arguments, return value, thrown exceptions, side effects.
- Inline comments only for essential *why*. Never leave stale docstrings or commented-out code.

```julia
"""
    Pricing

Order pricing.
Invariant: every total is an integer number of cents, never a Float64.
"""
module Pricing

"""
    apply_discount(total_cents::Integer, discount_percent::Integer) -> Int

Apply a percentage discount to a total in cents.
Throws `ArgumentError` if `discount_percent` is outside 0-100.
"""
function apply_discount(total_cents::Integer, discount_percent::Integer)
    0 <= discount_percent <= 100 || throw(ArgumentError("discount_percent must be within 0-100"))
    return (total_cents * (100 - discount_percent)) ÷ 100
end

end # module
```

## 2. Decomposition and naming

- Split procedures into small functions named after the step they perform, even if used once. Keep the public API minimal (export only what is needed; Julia functions are public by default inside a module).
- One responsibility per function; intention-revealing snake_case names; no unnecessary abbreviations.
- Never exceed two levels of nesting. Extract a function, use guard clauses / early returns, or a collection pipeline.

```julia
parse_raw_items(raw) = ...
validate_items(items) = ...
deduplicate(items) = ...

load_items(raw) = deduplicate(validate_items(parse_raw_items(raw)))
```

## 3. Functional style

- Prefer immutability where practical (`const`, immutable `struct`s) and declarative operations: `map`, `filter`, `reduce`, comprehensions, broadcasting (`f.(xs)`).
- Transform collections instead of building them with `for` + `push!`.
- Use a plain `for` loop when genuinely clearer (early exit via `break`, multiple accumulators). Readability beats avoiding loops.

```julia
adult_names = [p.name for p in people if p.age >= 18]
total = sum(i.price * i.quantity for i in order.items)
```

## 4. Branching

- Julia's right abstraction for "branching on a type" is **multiple dispatch**, not if/else chains or switch. Define one method per variant of a sealed-ish type and let dispatch pick it; unknown types fall through to a catch-all method that throws.
- At external boundaries, parse unknown values explicitly (a `parse_status` returning `nothing`/throwing on unknown). Never silently map invalid input to a default.

```julia
abstract type Status end
struct Pending <: Status end
struct Shipped <: Status end
struct Delivered <: Status end

describe(::Pending)   = "waiting to ship"
describe(::Shipped)   = "on the way"
describe(::Delivered) = "arrived"
describe(s::Status)   = error("unhandled status: $(typeof(s))") # loud, not silent
```

## 5. Finite states and data boundaries

- Represent closed sets as an `abstract type` with one `struct` subtype per state (Julia's sealed-type idiom), or `@enum`. Never free-form strings/Ints for internal state, and never boolean clusters for one state — one status field of the abstract type.
- Parse and validate external data at the boundary (`parse_status(raw::AbstractString)` returning the typed value or throwing), then pass typed values inward. Preserve the wire format at the edge: raw strings/dicts for I/O, domain types inside.
- Make invalid states unrepresentable: inner constructors with `@assert`/validation, immutable structs.

```julia
abstract type Status end
struct Pending <: Status end
struct Shipped <: Status end
struct Delivered <: Status end

function parse_status(raw::AbstractString)::Status
    raw == "pending"   && return Pending()
    raw == "shipped"   && return Shipped()
    raw == "delivered" && return Delivered()
    throw(ArgumentError("unknown status: $raw"))
end
```

## 6. Object-oriented style: composition over inheritance

The modern Julia style is **composition over inheritance** — multiple dispatch on composed types replaces class hierarchies.

- Prefer "has a" over "is a": structs hold collaborators as fields (injected via constructors). Keep `abstract type` hierarchies shallow and use them for dispatch, not behavior inheritance.
- Share behavior with generic functions over multiple types (duck typing via dispatch), not deep subtype trees.
- If a module uses object composition, list the design patterns you applied (Strategy, Factory, Repository, ...) in the module docstring header.

```julia
"""
    HttpClient

Patterns used: Strategy, Dependency Injection.
"""
struct HttpClient
    retry::RetryPolicy # composed field, not inherited
end

abstract type RetryPolicy end
struct SleepBackoff <: RetryPolicy end

before_retry(::SleepBackoff, attempt::Int) = sleep(2.0^attempt)
```
