# Elixir Code Style

Drop this file in a project (e.g. `STYLE.md` or `doc/style.md`) and tell your LLM to follow it.
This ports a language-agnostic style to Elixir's idioms.
**Target language version:** Elixir 1.18 (OTP 28) — most recent stable at time of writing.

## 1. Documentation

- Document every module with `@moduledoc`, every public function with `@doc`, and types with `@type`/`@spec`, valid for ExDoc.
- Module doc: responsibility + invariants. Type doc: meaning + valid states. Function doc: purpose + contract — params, return value, side effects (`@spec` states the contract).
- Inline comments only for essential *why*. Never leave stale docs or commented-out code.

```elixir
defmodule Pricing do
  @moduledoc """
  Order pricing.
  Invariant: every total is an integer number of cents, never a float.
  """

  @doc """
  Applies a percentage discount to a total in cents.

  Returns `{:ok, amount}` or `{:error, :invalid_discount}`.
  """
  @spec apply_discount(non_neg_integer(), 0..100) :: {:ok, non_neg_integer()} | {:error, :invalid_discount}
  def apply_discount(total_cents, discount_percent) when discount_percent in 0..100 do
    {:ok, div(total_cents * (100 - discount_percent), 100)}
  end

  def apply_discount(_total_cents, _discount_percent), do: {:error, :invalid_discount}
end
```

## 2. Decomposition and naming

- Split procedures into small private functions (`defp`) named after the step they perform, even if used once. Keep the public API minimal (`@doc false` or `defp` for internals).
- One responsibility per function; intention-revealing snake_case names; no unnecessary abbreviations.
- Never exceed two levels of nesting. Extract a `defp`, use guard clauses / early returns (multiple clauses), `with`, or an `Enum` pipeline.

```elixir
defp parse_raw_items(raw), do: ...
defp validate_items(items), do: ...
defp deduplicate(items), do: ...

def load_items(raw) do
  raw |> parse_raw_items() |> validate_items() |> deduplicate()
end
```

## 3. Functional style

- Elixir data is immutable by default. Prefer declarative `Enum` pipelines: `Enum.map`, `Enum.filter`, `Enum.reduce`, `Enum.flat_map`, and the pipe operator `|>`.
- Transform collections instead of recursing manually; use recursion/`reduce` when clearer. Readability first.

```elixir
adult_names = people |> Enum.filter(&(&1.age >= 18)) |> Enum.map(& &1.name)
total = Enum.reduce(order.items, 0, fn item, sum -> sum + item.price * item.quantity end)
```

## 4. Branching

- Branch on finite states with `case` over tagged tuples / atoms and pattern matching — make every clause explicit; end with a clause that raises on unknown values so nothing is silently swallowed. (Elixir has no enums; use atoms in a closed set, validated at the boundary.)
- At external boundaries, parse unknown values explicitly (`{:ok, v} | {:error, reason}`), never convert invalid input into a default.

```elixir
@type status :: :pending | :shipped | :delivered

@spec describe(status()) :: String.t()
def describe(status) do
  case status do
    :pending -> "waiting to ship"
    :shipped -> "on the way"
    :delivered -> "arrived"
    other -> raise ArgumentError, "unknown status: #{inspect(other)}"
  end
end
```

## 5. Finite states and data boundaries

- Represent closed sets as atoms in a `@type` union (e.g. `@type status :: :pending | :shipped | :delivered`), or tagged tuples (`{:ok, value} | {:error, reason}`) for fallible operations. Never free-form strings for internal state, and never boolean clusters for one state.
- Parse and validate external data at the boundary (in `from_map`/`from_json` functions returning `{:ok, t} | {:error, reason}`), then pass typed values inward. Preserve the wire format at the edge: plain maps for JSON, typed structs inside.
- Make invalid states unrepresentable: `@enforce_keys` on structs, `defstruct` + validation in `new/1`, typed tuples.

```elixir
defmodule Status do
  @type t :: :pending | :shipped | :delivered

  @spec parse(String.t()) :: {:ok, t()} | {:error, :unknown_status}
  def parse("pending"), do: {:ok, :pending}
  def parse("shipped"), do: {:ok, :shipped}
  def parse("delivered"), do: {:ok, :delivered}
  def parse(_other), do: {:error, :unknown_status}
end
```

## 6. Object-oriented style: composition over inheritance

Elixir has no classes and no inheritance. The trait-like mechanism is **protocols and behaviours**, and the modern style is composing small modules.

- Model polymorphism with `defprotocol` (dispatch on data type) and shared contracts with `@behaviour` + `@callback` — these are Elixir's traits.
- Compose behaviour with small modules and pass dependencies as arguments or via `Application` config / process state ("has a", not "is a"). GenServers hold composed state, not inherited behaviour.
- If a module uses protocol/behaviour-based design, list the design patterns you applied (Strategy, GenServer, Supervisor, Registry, ...) in the `@moduledoc` header.

```elixir
defmodule MyApp.HttpClient do
  @moduledoc """
  Patterns used: Strategy (protocol), Dependency Injection (process state).
  """

  defstruct [:retry_policy] # composed, not inherited

  def new(retry_policy), do: %__MODULE__{retry_policy: retry_policy}
end

defprotocol RetryPolicy do
  @spec before_retry(t(), pos_integer()) :: :ok
  def before_retry(policy, attempt)
end

defmodule RetryPolicy.SleepBackoff do
  defimpl RetryPolicy do
    def before_retry(_policy, attempt), do: Process.sleep(2 ** attempt * 1000)
  end
end
```
