# Python Code Style

Drop this file in a project (e.g. `STYLE.md` or `doc/style.md`) and tell your LLM to follow it.
This ports a language-agnostic style to Python's idioms.
**Target language version:** Python 3.14 — most recent stable at time of writing.

## 1. Documentation

- Give every module, class, and named function a docstring (PEP 257). Module docstring: responsibility + important invariants. Class docstring: meaning + valid states. Function docstring: purpose + contract — parameters, return value, raised exceptions, side effects (Google or NumPy docstring format).
- Keep docstrings valid for Sphinx/pdoc; use `:param:`, `:returns:`, `:raises:` or Google-style `Args:`/`Returns:`/`Raises:`.
- Inline comments only for essential *why* (non-obvious invariant, safety constraint, workaround). Prefer clear names over comments narrating what the code does.
- Update docstrings with the code. Never leave stale docstrings or commented-out code.

```python
"""Order pricing module.

Invariant: every total is computed in integer cents, never floats.
"""

def apply_discount(total_cents: int, discount_percent: int) -> int:
    """Apply a percentage discount to a total.

    Args:
        total_cents: Non-negative amount in cents.
        discount_percent: 0-100.

    Returns:
        The discounted amount in cents, never negative.

    Raises:
        ValueError: If discount_percent is outside 0-100.
    """
    if not 0 <= discount_percent <= 100:
        raise ValueError("discount_percent must be within 0-100")
    return total_cents * (100 - discount_percent) // 100
```

## 2. Decomposition and naming

- Split procedures into small private helpers (`_prefixed`) named after the step they perform, even if used once.
- One responsibility per function; keep the public API minimal (use `__all__`).
- Intention-revealing names; no unnecessary abbreviations.
- Never exceed two levels of conditional/loop nesting. Extract a helper, use guard clauses / early returns, `match`, or a pipeline (`map`/`filter`/generator expression).

```python
def _parse_raw_items(raw: str) -> list[RawItem]: ...
def _validate_items(items: list[RawItem]) -> list[Item]: ...
def _deduplicate(items: list[Item]) -> list[Item]: ...

def load_items(raw: str) -> list[Item]:
    """Parse, validate and deduplicate raw item data."""
    return _deduplicate(_validate_items(_parse_raw_items(raw)))
```

## 3. Functional style

- Prefer immutable values (`tuple`, `frozenset`, `NamedTuple`, `dataclass(frozen=True)`) and declarative operations: `map`, `filter`, `functools.reduce`, comprehensions, `itertools`.
- Transform collections instead of building them with manual loops and mutation.
- Use a plain loop when it is genuinely clearer. Correctness and readability beat avoiding loops dogmatically.

```python
# Preferred: declarative transformation
adult_names = [p.name for p in people if p.age >= 18]
total = sum(item.price * item.quantity for item in order.items)

# A plain loop is fine when clearer
for attempt in range(3):
    if try_connect(attempt):
        break
```

## 4. Branching

- Branch on enums/variants/status with an exhaustive `match` statement (Python 3.10+), not if/else chains.
- Make the match exhaustive: handle every case; end with `case _:` only when you explicitly reject unknown values with `raise`/`assert_never` (use `typing.assert_never`).
- At external boundaries, explicitly parse/reject/map unknown values (e.g. `Status(raw)` in a try/except, or a mapping dict). Never silently convert invalid input into a default.

```python
from enum import Enum

class Status(Enum):
    PENDING = "pending"
    SHIPPED = "shipped"
    DELIVERED = "delivered"

def describe(status: Status) -> str:
    match status:
        case Status.PENDING:
            return "waiting to ship"
        case Status.SHIPPED:
            return "on the way"
        case Status.DELIVERED:
            return "arrived"
        case _:
            raise ValueError(f"unknown status: {status!r}")
```

## 5. Finite states and data boundaries

- Represent closed sets (status, kind, role, channel) as `enum.Enum` (or `enum.StrEnum`/`IntEnum` when a wire value exists). Never free-form strings or ints for state.
- Never encode one state as independent booleans (`is_ready`, `is_valid`, ...). Use one enum field.
- Parse and validate external data at the boundary (e.g. with `pydantic`, `dataclasses` + validation, or explicit constructors), then pass typed values inward. Preserve the established wire format at the boundary.
- Use the type system to make invalid states unrepresentable: `dataclass(frozen=True)`, `typing.Literal` for small closed sets, `NewType` to distinguish domain types.

```python
from pydantic import BaseModel

class OrderStatusModel(BaseModel):
    """Wire format for order status. Do not change the values."""
    status: Literal["pending", "shipped", "delivered"]

def parse_status(raw: OrderStatusModel) -> Status:
    return Status(raw.status)  # rejects unknown values with ValueError
```

## 6. Object-oriented style: composition over inheritance

Python has no traits, but the modern style is the same idea: **compose behavior from small units instead of deep inheritance hierarchies.**

- Prefer "has a" over "is a": build objects by composing collaborators, and inject them (constructor injection).
- Reuse behavior with `typing.Protocol` (structural interfaces), mixins (small classes providing one capability), or plain functions. Avoid inheritance chains deeper than one level; `object` subclassing only for real domain types.
- If a file uses OOP, list the design patterns you applied (Strategy, Factory, Repository, Observer, Adapter, ...) in the module docstring header.

```python
class RetryPolicy(Protocol):
    def before_retry(self, attempt: int) -> None: ...

class SleepBackoff:
    """Strategy: wait longer after each attempt."""
    def before_retry(self, attempt: int) -> None:
        time.sleep(2 ** attempt)

class HttpClient:
    """Uses a RetryPolicy strategy; patterns used: Strategy, Dependency Injection."""
    def __init__(self, retry: RetryPolicy) -> None:
        self._retry = retry
```
