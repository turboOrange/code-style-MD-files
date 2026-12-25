# Haskell Code Style

Drop this file in a project (e.g. `STYLE.md` or `doc/style.md`) and tell your LLM to follow it.
This ports a language-agnostic style to Haskell's idioms.
**Target language version:** GHC 9.12 (Haskell2010 + GHC2024) — most recent stable at time of writing.

## 1. Documentation

- Document every module, type, and exported function with Haddock comments (`-- |` above definitions, `{- | -}` blocks), valid for Haddock including links and examples.
- Module doc: responsibility + invariants. Type doc: meaning + valid states. Function doc: purpose + contract — arguments, return value, exceptions (via `Either`/`IO`), side effects.
- Inline comments only for essential *why* (non-obvious invariants, performance). Never leave stale docs or commented-out code.

```haskell
-- | Order pricing.
-- Invariant: every total is an integer number of cents, never a Double.
module Pricing (applyDiscount) where

-- | Apply a percentage discount to a total.
-- @totalCents@ must be non-negative, @discountPercent@ within 0-100.
-- Returns 'Left' with an error message on invalid discount.
applyDiscount :: Int -> Int -> Either String Int
applyDiscount totalCents discountPercent
  | discountPercent < 0 || discountPercent > 100 =
      Left "discountPercent must be within 0-100"
  | otherwise = Right (totalCents * (100 - discountPercent) `div` 100)
```

## 2. Decomposition and naming

- Split logic into small top-level (or `where`-local) functions named after the step they perform, even if used once. Export only the public API via the export list.
- One responsibility per function; intention-revealing camelCase names; no unnecessary abbreviations.
- Never exceed two levels of nesting: extract a helper, use guards, or compose with `>>=`/`do` instead of deep `if` nesting.

```haskell
parseRawItems :: String -> Either String [RawItem]
validateItems :: [RawItem] -> [Item]
deduplicate :: [Item] -> [Item]

loadItems :: String -> Either String [Item]
loadItems raw = deduplicate . validateItems <$> parseRawItems raw
```

## 3. Functional style

- Haskell is already functional: prefer pure functions, immutable values, and composition (`(.)`, `<$>`, `>>=`).
- Transform collections with `map`, `filter`, `foldr`/`foldl'` (use `Data.List.foldl'`), `concatMap`, not loops — there are no loops.

```haskell
adultNames :: [Person] -> [String]
adultNames = map name . filter ((>= 18) . age)

total :: [Item] -> Int
total = foldl' (\sum item -> sum + price item * quantity item) 0
```

## 4. Branching

- Branch on finite states with exhaustive pattern matching in a function equation or `case` — compile with `-Wincomplete-patterns` (and `-Werror`) so a new constructor is an error until handled.
- Do not use catch-all patterns to silently hide internal states. At external boundaries, parse unknown values explicitly (a `parseStatus :: String -> Maybe Status` or `Either`), never default invalid input.

```haskell
data Status = Pending | Shipped | Delivered deriving (Eq, Show)

describe :: Status -> String
describe Pending   = "waiting to ship"
describe Shipped   = "on the way"
describe Delivered = "arrived"
-- exhaustive: adding a constructor triggers -Wincomplete-patterns
```

## 5. Finite states and data boundaries

- Represent closed sets as sum types (`data Status = ...`), `newtype` wrappers for domain values. Never free-form strings/ints for state, never boolean clusters for one state.
- Parse and validate external data at the boundary (a `parse`/`fromJSON` returning `Either String T` or `Maybe T`), pass typed values inward. Preserve the wire format at the edge: keep raw aeson `Value`/DTO at the boundary, convert to the domain ADT inside.
- Make invalid states unrepresentable: smart constructors, `newtype` + validation, GADTs for typed states.

```haskell
data Status = Pending | Shipped | Delivered

parseStatus :: String -> Either String Status
parseStatus "pending"   = Right Pending
parseStatus "shipped"   = Right Shipped
parseStatus "delivered" = Right Delivered
parseStatus other       = Left ("unknown status: " <> other)
```

## 6. Object-oriented style: composition over inheritance

Haskell has no classes or inheritance. The trait-like mechanism is **type classes**, and the modern style is composition of small type-class-constrained functions.

- Model behavior as type classes with one capability and default implementations (the "traits"); compose them with multiple constraints (`(RetryPolicy m, MonadIO m) => ...`).
- "Has a" over "is a": pass capabilities as constraints or record fields (e.g. a `newtype` wrapper holding a `RetryPolicy` dictionary), never inheritance hierarchies.
- If a module uses type-class-based design, list the design patterns you applied (Strategy, Reader/ReaderT, Interpreter, ...) in the module's Haddock header.

```haskell
{- | Patterns used: Strategy (type class), Dependency Injection (constraint). -}

-- | The "trait": a capability with a default implementation.
class RetryPolicy m where
  beforeRetry :: Int -> m ()
  default beforeRetry :: MonadIO m => Int -> m ()
  beforeRetry attempt = liftIO (threadDelay (1000000 * 2 ^ attempt))

newtype HttpClient m a = HttpClient { runClient :: m a } -- composed capability
```
