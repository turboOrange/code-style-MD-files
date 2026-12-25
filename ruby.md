# Ruby Code Style

Drop this file in a project (e.g. `STYLE.md` or `doc/style.md`) and tell your LLM to follow it.
This ports a language-agnostic style to Ruby's idioms.
**Target language version:** Ruby 3.4 — most recent stable at time of writing.

## 1. Documentation

- Document every file, class/module, and public method with RDoc comments (`# ...` above the definition), valid for RDoc/YARD: responsibility + invariants at the top, contract on methods.
- File doc: responsibility + invariants. Class/module doc: meaning + valid states. Method doc: purpose + contract — params, return value, raised errors, side effects.
- Inline comments only for essential *why*. Never leave stale comments or commented-out code.

```ruby
# Order pricing.
# Invariant: every total is an integer number of cents, never a Float.
module Pricing
  # Applies a percentage discount to a total.
  # @param total_cents [Integer] non-negative amount in cents
  # @param discount_percent [Integer] value within 0-100
  # @return [Integer] the discounted amount in cents, never negative
  # @raise [ArgumentError] if discount_percent is outside 0-100
  def self.apply_discount(total_cents, discount_percent)
    raise ArgumentError, "discount_percent must be within 0-100" unless (0..100).cover?(discount_percent)
    total_cents * (100 - discount_percent) / 100
  end
end
```

## 2. Decomposition and naming

- Split procedures into small private methods named after the step they perform, even if used once. Keep the public API minimal.
- One responsibility per method; intention-revealing snake_case names; no unnecessary abbreviations.
- Never exceed two levels of nesting. Extract a private method, use guard clauses / early returns, `case/in` pattern matching, or an Enumerable pipeline.

```ruby
private def parse_raw_items(raw) = ...
private def validate_items(items) = ...
private def deduplicate(items) = ...

def load_items(raw)
  deduplicate(validate_items(parse_raw_items(raw)))
end
```

## 3. Functional style

- Prefer immutable values (`frozen_string_literal: true`, `.freeze` on shared constants, `Struct`/`Data.define`) and declarative Enumerable operations: `map`, `filter`/`select`, `reject`, `reduce`/`inject`, `flat_map`, `tally`.
- Transform collections instead of building them with `each` + `<<`.
- Use a plain `each` loop when genuinely clearer (early exit with `break`, side effects). Readability beats avoiding loops.

```ruby
adult_names = people.select { |p| p.age >= 18 }.map(&:name)
total = order.items.sum { |item| item.price * item.quantity }
```

## 4. Branching

- Branch on finite states with `case ... in` pattern matching (Ruby 3.0+) over symbols/classes, never if/else chains on strings.
- Make matching exhaustive and loud: end with an `else` (or `in _`) that raises, so unknown values are rejected, not swallowed. At external boundaries, validate explicitly (a `parse` class method raising on unknown input). Never silently default invalid input.

```ruby
Status = Data.define(:name) # or use symbols: :pending, :shipped, :delivered

def describe(status)
  case status
  in :pending   then "waiting to ship"
  in :shipped   then "on the way"
  in :delivered then "arrived"
  else raise ArgumentError, "unknown status: #{status.inspect}"
  end
end
```

## 5. Finite states and data boundaries

- Represent closed sets as symbols (`:pending`), a `Data`/`Struct` per state, or a small class hierarchy. Never free-form strings for internal state, and never boolean clusters (`ready?`, `valid?`) for one state — use one status field.
- Parse and validate external data at the boundary (a `from_hash`/`parse` class method that raises on unknown values), then pass typed values inward. Preserve the wire format at the edge: plain hashes/JSON at the boundary, domain objects inside.
- Make invalid states unrepresentable where practical: private constructors (`private_class_method :new`) + validating factories.

```ruby
module Status
  ALL = %i[pending shipped delivered].freeze

  def self.parse(raw)
    sym = raw.to_sym
    raise ArgumentError, "unknown status: #{raw.inspect}" unless ALL.include?(sym)
    sym
  end
end
```

## 6. Object-oriented style: composition over inheritance

The modern Ruby style is **composition over inheritance** — modules as traits/mixins are Ruby's native "trait-like" mechanism.

- Prefer "has a" over "is a": objects hold collaborators (injected via `initialize`). Reuse behavior with `include`/`extend` of small single-purpose modules (mixins), not deep class hierarchies.
- Keep inheritance to one level, only for true domain specialization; prefer duck-typed composition.
- If a class uses OOP patterns, list them in the file's top header comment (e.g. `# Patterns used: Strategy, Repository`).

```ruby
# Patterns used: Strategy, Dependency Injection.
class HttpClient
  def initialize(retry_policy)
    @retry = retry_policy # composed module, not inherited
  end
end

module RetryPolicy
  def before_retry(attempt)
    sleep(2**attempt)
  end
end

class SleepBackoff
  include RetryPolicy # the "trait"
end
```
