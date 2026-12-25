# C Code Style

Drop this file in a project (e.g. `STYLE.md` or `doc/style.md`) and tell your LLM to follow it.
This ports a language-agnostic style to C (C11/C17) idioms.
**Target language version:** C23 — most recent stable at time of writing.

## 1. Documentation

- Document every header file, type, and function with Doxygen comments (`/** */` in headers, `///` allowed), valid for Doxygen: `@file`, `@brief`, `@param`, `@return`, `@retval`, `@note`, links.
- File doc: responsibility + invariants. Type doc: meaning + valid states. Function doc: purpose + contract — params, return value, error codes, side effects.
- Inline comments only for essential *why* (invariants, safety constraints, hardware constraints). Never leave stale docs or commented-out code.

```c
/**
 * @file
 * @brief Order pricing.
 * @invariant Every total is an integer number of cents, never a floating point value.
 */

/**
 * @brief Apply a percentage discount to a total.
 * @param total_cents Non-negative amount in cents.
 * @param discount_percent Value within 0-100.
 * @return The discounted amount in cents, never negative.
 * @retval -1 (with errno = EINVAL) if discount_percent is outside 0-100.
 */
int64_t apply_discount(int64_t total_cents, int discount_percent);
```

## 2. Decomposition and naming

- Split procedures into small `static` functions named after the step they perform, even if used once. Non-`static` functions only for the public API declared in the header.
- One responsibility per function; intention-revealing `snake_case` names; no unnecessary abbreviations.
- Never exceed two levels of nesting. Extract a `static` function, use guard clauses / early returns.

```c
static int parse_raw_items(const char *raw, raw_item_t *out, size_t *out_len) { /* ... */ }
static void validate_items(const raw_item_t *raw, size_t raw_len, item_t *out, size_t *out_len) { /* ... */ }
static void deduplicate(const item_t *items, size_t len, item_t *out, size_t *out_len) { /* ... */ }

int load_items(const char *raw, item_t *out, size_t *out_len) {
    raw_item_t raw_items[MAX_ITEMS];
    size_t raw_len;
    if (parse_raw_items(raw, raw_items, &raw_len) != 0) return -1;
    item_t valid[MAX_ITEMS];
    size_t valid_len;
    validate_items(raw_items, raw_len, valid, &valid_len);
    deduplicate(valid, valid_len, out, out_len);
    return 0;
}
```

## 3. Functional style

- Prefer immutable values (`const`) and avoid mutating input parameters (use `restrict` only when true).
- Prefer transforming arrays in place with clear passes (`qsort` with comparator, filter pass, reduce pass) over building arrays with nested loops.
- Use a plain loop when genuinely clearer (early exit). Readability and correctness beat dogma. In C there is no `map`/`filter`: write the intent as a single-purpose pass.

```c
/* filter pass, then transform pass — declarative intent */
size_t kept = 0;
for (size_t i = 0; i < people_len; i++) {
    if (people[i].age >= 18) adult_names[kept++] = people[i].name;
}
```

## 4. Branching

- Branch on finite states with an exhaustive `switch` over an `enum`. Compile with `-Wall -Wswitch-enum` so a new enum value is a warning/error until every branch is updated.
- Do not add a `default:` that silently swallows internal states. At external boundaries, parse unknown strings explicitly into the enum and return an error on unknown values. Never silently map invalid input to a default.

```c
typedef enum { STATUS_PENDING, STATUS_SHIPPED, STATUS_DELIVERED } status_t;

int parse_status(const char *raw, status_t *out) {
    if (strcmp(raw, "pending") == 0)   { *out = STATUS_PENDING;   return 0; }
    if (strcmp(raw, "shipped") == 0)   { *out = STATUS_SHIPPED;   return 0; }
    if (strcmp(raw, "delivered") == 0) { *out = STATUS_DELIVERED; return 0; }
    return -1; /* reject unknown values */
}

const char *describe(status_t s) {
    switch (s) { /* -Wswitch-enum: exhaustive */
        case STATUS_PENDING:   return "waiting to ship";
        case STATUS_SHIPPED:   return "on the way";
        case STATUS_DELIVERED: return "arrived";
    }
    return "unknown"; /* unreachable for valid status_t */
}
```

## 5. Finite states and data boundaries

- Represent closed sets as `enum`s. Never free-form strings/ints for state, and never encode one state as independent booleans (`is_ready`, `is_valid`) — use one `state` field of enum type.
- Parse and validate external data at the boundary (a `parse_*` function returning 0/-1), then pass typed values inward. Preserve the wire format at the edge: raw struct for I/O, domain struct inside.
- Make invalid states unrepresentable where practical: opaque structs (`typedef struct order order_t;` with the definition in the .c file) so only validating constructors can create them.

```c
typedef struct { char status[16]; } wire_order_t; /* wire format, do not change */
typedef struct order order_t;                    /* opaque domain type */

order_t *order_from_wire(const wire_order_t *w); /* NULL on invalid status */
```

## 6. Object-oriented style: composition over inheritance

C has no classes or inheritance. The modern "trait-like" style in C is **composition with function pointers / ops structs** — the same idea as traits.

- Model objects as opaque structs that *contain* a pointer to a small "vtable" of behavior (`struct retry_policy { void (*before_retry)(int attempt); void *ctx; }`) plus the data they need. "Has a" over "is a".
- Keep one struct per responsibility; compose them by embedding pointers, not by giant god-structs.
- If a module uses this object style, list the design patterns you applied (Strategy, Factory, Observer, ...) in the file's top `/** @file */` header comment.

```c
/**
 * @file
 * @brief HTTP client. Patterns used: Strategy, Dependency Injection.
 */

typedef struct {
    void (*before_retry)(void *ctx, int attempt);
    void *ctx;
} retry_policy_t; /* the "trait" */

typedef struct {
    retry_policy_t retry; /* composed, not inherited */
} http_client_t;
```
