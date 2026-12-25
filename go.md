# Go Code Style

Drop this file in a project (e.g. `STYLE.md` or `doc/style.md`) and tell your LLM to follow it.
This ports a language-agnostic style to Go's idioms.
**Target language version:** Go 1.25 — most recent stable at time of writing.

## 1. Documentation

- Document every exported package, type, and function with godoc comments starting with the identifier name (`// Package foo ...`, `// Foo ...`). Package comment: responsibility + invariants. Type comment: meaning + valid states. Function comment: purpose + contract — params, returns, errors, side effects.
- Inline comments only for essential *why* (non-obvious invariants, safety constraints). Never leave stale comments or commented-out code.

```go
// Package pricing computes order totals.
// Invariant: every total is an integer number of cents, never a float.
package pricing

// ApplyDiscount applies a percentage discount to a total in cents.
// It returns an error if discountPercent is outside 0-100.
func ApplyDiscount(totalCents int64, discountPercent int) (int64, error) {
	if discountPercent < 0 || discountPercent > 100 {
		return 0, fmt.Errorf("discountPercent %d outside 0-100", discountPercent)
	}
	return totalCents * int64(100-discountPercent) / 100, nil
}
```

## 2. Decomposition and naming

- Split procedures into small unexported functions named after the step they perform, even if used once. Export only the public API.
- One responsibility per function; intention-revealing CamelCase names; no unnecessary abbreviations (except established ones like `ID`, `URL`, `HTTP`).
- Never exceed two levels of nesting. Extract a function, use guard clauses / early returns, or the `slices`/`maps` package pipelines.

```go
func parseRawItems(raw string) ([]RawItem, error) { /* ... */ }
func validateItems(items []RawItem) []Item          { /* ... */ }
func deduplicate(items []Item) []Item                { /* ... */ }

func LoadItems(raw string) ([]Item, error) {
	rawItems, err := parseRawItems(raw)
	if err != nil {
		return nil, err
	}
	return deduplicate(validateItems(rawItems)), nil
}
```

## 3. Functional style

- Prefer immutable values: never mutate function parameters (copy slices/maps you change), use `slices.Concat`, `slices.DeleteFunc`, `maps.Clone`.
- Prefer declarative transforms: `slices.Map` (Go 1.23+), `slices.DeleteFunc`, `slices.SortFunc`, or a simple `for` with append when clearer.
- Use a plain `for` loop when genuinely clearer (early exit, error propagation). Readability beats dogma.

```go
names := slices.Map(people, func(p Person) string { return p.Name }) // filtered first with slices.DeleteFunc
total := int64(0)
for _, item := range order.Items {
	total += item.Price * item.Quantity
}
```

## 4. Branching

- Branch on finite states with an exhaustive `switch` on a typed value. Add a `default:` that returns an error for unknown values — Go will not force exhaustiveness, so make the loud failure explicit.
- At external boundaries, parse/validate unknown strings into the typed value explicitly (`ParseStatus(string) (Status, error)`). Never silently map invalid input to a default.

```go
type Status int

const (
	StatusPending Status = iota
	StatusShipped
	StatusDelivered
)

func ParseStatus(raw string) (Status, error) {
	switch raw {
	case "pending":
		return StatusPending, nil
	case "shipped":
		return StatusShipped, nil
	case "delivered":
		return StatusDelivered, nil
	default:
		return 0, fmt.Errorf("unknown status %q", raw)
	}
}

func describe(s Status) (string, error) {
	switch s {
	case StatusPending:
		return "waiting to ship", nil
	case StatusShipped:
		return "on the way", nil
	case StatusDelivered:
		return "arrived", nil
	default:
		return "", fmt.Errorf("unhandled status %d", s)
	}
}
```

## 5. Finite states and data boundaries

- Represent closed sets as a named type with typed constants (`type Status int` + consts), never free-form strings/ints or boolean clusters (`IsReady`, `IsValid`, ...). One state field, not flags.
- Parse and validate external data at the boundary (in `Parse*`/`UnmarshalJSON` functions), pass typed values inward. Preserve the wire format at the edge: keep the raw struct for JSON, convert to the domain type inside.
- Make invalid states unrepresentable where practical: constructors that validate, unexported fields with getters.

```go
type wireOrder struct {
	Status string `json:"status"` // wire format, do not change
}

type Order struct {
	Status Status // domain type
}

func orderFromWire(w wireOrder) (Order, error) {
	status, err := ParseStatus(w.Status)
	if err != nil {
		return Order{}, err
	}
	return Order{Status: status}, nil
}
```

## 6. Object-oriented style: composition over inheritance

Go has no inheritance — its idiomatic "trait-like" style is **small interfaces + struct embedding**, which is exactly the modern OOP you want.

- Define small interfaces at the consumer (`type RetryPolicy interface { BeforeRetry(attempt int) }`), accept them as fields, and inject them. "Has a" over "is a".
- Reuse behavior with struct embedding of concrete collaborators, never deep type hierarchies.
- If a file uses interface-based design, list the design patterns you applied (Strategy, Repository, Adapter, ...) in the file's top package comment.

```go
// Package httpclient fetches URLs with retries.
// Patterns used: Strategy, Dependency Injection.
package httpclient

type RetryPolicy interface {
	BeforeRetry(attempt int)
}

type SleepBackoff struct{}

func (SleepBackoff) BeforeRetry(attempt int) { time.Sleep(time.Duration(1<<attempt) * time.Second) }

type Client struct {
	retry RetryPolicy // composed, not inherited
}
```
