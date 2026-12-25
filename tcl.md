# Tcl Code Style

Drop this file in a project (e.g. `STYLE.md` or `doc/style.md`) and tell your LLM to follow it.
This ports a language-agnostic style to Tcl's idioms (Tcl 8.6+, works on 9.0).
**Target language version:** Tcl 9.0 — most recent stable at time of writing.

## 1. Documentation

- Document every file, namespace, and proc with comments (`#`) in TclOO/TclADoc style, placed directly above the definition.
- File header comment: responsibility + invariants. Class/proc comment: meaning + valid states; proc comment: purpose + contract — args, returns, errors (`return -code error`), side effects.
- Inline comments only for essential *why*. Never leave stale comments or commented-out code.

```tcl
# Order pricing module.
# Invariant: every total is an integer number of cents, never a floating point value.

namespace eval ::pricing {}

# Apply a percentage discount to a total.
# @param total_cents non-negative integer amount in cents
# @param discount_percent integer within 0-100
# @return discounted amount in cents, never negative
# @error if discount_percent is outside 0-100
proc ::pricing::apply_discount {total_cents discount_percent} {
    if {$discount_percent < 0 || $discount_percent > 100} {
        return -code error "discount_percent must be within 0-100"
    }
    return [expr {$total_cents * (100 - $discount_percent) / 100}]
}
```

## 2. Decomposition and naming

- Split procedures into small procs named after the step they perform, even if used once. Keep procs inside a namespace; export only the public API.
- One responsibility per proc; intention-revealing snake_case names; no unnecessary abbreviations.
- Never exceed two levels of nesting. Extract a proc, use guard clauses / early returns (`if {...} { return ... }`), `switch`, or a pipeline (`tcl::map` / `tcl::filter` from the Tcl 8.6 `tcl::mathop` + lambda style, or `::tcl::foreach`).

```tcl
namespace eval ::loader {
    proc parse_raw_items {raw} { ... }
    proc validate_items {items} { ... }
    proc deduplicate {items} { ... }

    proc load_items {raw} {
        return [deduplicate [validate_items [parse_raw_items $raw]]]
    }
}
```

## 3. Functional style

- Prefer immutable values: pass data as values (lists/dicts are value types in Tcl), avoid `upvar` mutation of caller variables except for explicit output params.
- Prefer declarative transforms over manual loops: `tcl::map`, `tcl::filter` (Tcl 8.6+ with `apply`), or `lmap` (8.6) instead of `foreach` + `lappend`.
- Use a plain `foreach`/`for` loop when genuinely clearer (early exit via `break`, multiple accumulators). Readability beats avoiding loops.

```tcl
set adult_names [lmap p $people { if {[dict get $p age] >= 18} { dict get $p name } }]
# or with a filter+map pipeline when the intent is transformation
```

## 4. Branching

- Branch on finite states with an exhaustive `switch` over a validated value, never if/elseif chains on raw strings. Make the `-default` arm an explicit error so unknown states are loud.
- At external boundaries, validate unknown strings explicitly with a parse proc that returns an error on unknown input. Never silently map invalid input to a default.

```tcl
proc ::pricing::parse_status {raw} {
    switch -- $raw {
        pending   { return pending }
        shipped   { return shipped }
        delivered { return delivered }
        default   { return -code error "unknown status: $raw" }
    }
}

proc ::pricing::describe {status} {
    switch -- $status {
        pending   { return "waiting to ship" }
        shipped   { return "on the way" }
        delivered { return "arrived" }
        default   { return -code error "unhandled status: $status" }
    }
}
```

## 5. Finite states and data boundaries

- Represent closed sets as a validated set of symbolic strings kept in a dict (`dict set STATUS pending 1 ...`) or as distinct constructor procs returning tagged dicts (`[dict create _tag pending]`). Never free-form unvalidated strings for internal state, and never boolean flags for one state — use one `status` field.
- Parse and validate external data at the boundary (a `parse_*` proc returning the value or `-code error`), then pass typed values inward. Preserve the wire format at the edge: raw strings/dicts for I/O, tagged domain values inside.
- Make invalid states unrepresentable where practical: namespace-encapsulated constructors (procs in a namespace, `namespace unknown` removed) so only validating procs create values.

```tcl
namespace eval ::status {
    variable all
    dict set all pending 1 shipped 1 delivered 1

    proc parse {raw} {
        if {![dict exists $all $raw]} {
            return -code error "unknown status: $raw"
        }
        return $raw
    }
}
```

## 6. Object-oriented style: composition over inheritance

TclOO has classes and inheritance, but the modern "trait-like" style is **roles/mixins via composition**, not deep class hierarchies.

- Prefer "has a" over "is a": objects hold collaborator objects as slots (injected via the constructor), not inherited behavior. In TclOO, use `mixin` for role-like behavior, or plain composition of objects.
- Keep inheritance to one level; prefer `oo::class` with composed members over deep `superclass` chains.
- If a class uses OOP patterns, list them in the file's top `#` header comment (e.g. "Patterns used: Strategy, Factory").

```tcl
# Patterns used: Strategy, Dependency Injection (composition).

oo::class create HttpClient {
    variable retry  # composed collaborator, not inherited
    constructor {retryPolicy} { set retry $retryPolicy }
    method get {url} { ... }
}

# The "trait": a role mixed into any class that needs it
oo::class create RetryPolicy {
    method before_retry {attempt} {
        after [expr {1000 * (2 ** $attempt)}]
    }
}
```
