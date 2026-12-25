# Lua Code Style

Drop this file in a project (e.g. `STYLE.md` or `doc/style.md`) and tell your LLM to follow it.
This ports a language-agnostic style to Lua's idioms (Lua 5.1+ / LuaJIT / Neovim, works on 5.4 too).
**Target language version:** Lua 5.4 — most recent stable at time of writing.

## 1. Documentation

- Document every file, module, and public function with LDoc-style comments (`---`), valid for LDoc/LuaLS: `---` above a function with `@param`, `@return`.
- File doc: responsibility + invariants. Table/type doc: meaning + valid states. Function doc: purpose + contract — params, return values, side effects.
- Inline comments only for essential *why*. Never leave stale comments or commented-out code.

```lua
--- Order pricing module.
-- Invariant: every total is an integer number of cents, never a float.

--- Apply a percentage discount to a total.
-- @param total_cents number non-negative amount in cents
-- @param discount_percent number value within 0-100
-- @return number discounted amount in cents, never negative
-- @raise error if discount_percent is outside 0-100
local function apply_discount(total_cents, discount_percent)
  if discount_percent < 0 or discount_percent > 100 then
    error("discount_percent must be within 0-100", 2)
  end
  return math.floor(total_cents * (100 - discount_percent) / 100)
end
```

## 2. Decomposition and naming

- Split procedures into small local functions named after the step they perform, even if used once. Keep the module's returned table minimal (the public API).
- One responsibility per function; intention-revealing snake_case names; no unnecessary abbreviations.
- Never exceed two levels of nesting. Extract a local function, use guard clauses / early returns, or a collection pipeline helper.

```lua
local function parse_raw_items(raw) ... end
local function validate_items(items) ... end
local function deduplicate(items) ... end

function M.load_items(raw)
  return deduplicate(validate_items(parse_raw_items(raw)))
end
```

## 3. Functional style

- Prefer immutable-ish data: `local` everywhere, do not mutate function arguments, build new tables rather than modifying inputs.
- Prefer declarative transforms over manual loops: use small `map`/`filter`/`reduce` helpers (or `vim.tbl_map` in Neovim) instead of `for` + `table.insert`.
- Use a plain `for` loop when genuinely clearer (early exit with `break`, multiple accumulators). Readability beats avoiding loops.

```lua
local function map(t, f)
  local out = {}
  for i, v in ipairs(t) do out[i] = f(v) end
  return out
end

local adult_names = map(
  vim.tbl_filter(function(p) return p.age >= 18 end, people),
  function(p) return p.name end
)
```

## 4. Branching

- Branch on finite states with a lookup table + explicit validation, never if/else chains on strings. Build the table so every known state has a handler, and reject unknown values loudly.
- At external boundaries, validate unknown strings via a parse function that returns `nil, err` on unknown input. Never silently map invalid input to a default.

```lua
local STATUS_HANDLERS = {
  pending = function() return "waiting to ship" end,
  shipped = function() return "on the way" end,
  delivered = function() return "arrived" end,
}

local function parse_status(raw)
  if STATUS_HANDLERS[raw] == nil then
    return nil, ("unknown status: %s"):format(tostring(raw))
  end
  return raw
end

local function describe(status)
  local handler = STATUS_HANDLERS[status]
  if handler == nil then error("unhandled status: " .. tostring(status), 2) end
  return handler()
end
```

## 5. Finite states and data boundaries

- Represent closed sets as string keys in a validated lookup table (Lua has no enums), or as distinct constructor functions returning tagged tables (`{ _tag = "pending" }`). Never free-form strings without validation, and never boolean clusters (`is_ready`, `is_valid`) for one state — use one `status` field.
- Parse and validate external data at the boundary (a `parse_*` function returning `value, err`), then pass typed tables inward. Preserve the wire format at the edge: plain decoded tables for JSON, tagged domain tables inside.
- Make invalid states unrepresentable where practical: constructor functions that validate, metatables with `__index` guards.

```lua
local Status = {}
Status.PENDING, Status.SHIPPED, Status.DELIVERED = "pending", "shipped", "delivered"
Status.ALL = { pending = true, shipped = true, delivered = true }

function Status.parse(raw)
  if not Status.ALL[raw] then
    return nil, ("unknown status: %s"):format(tostring(raw))
  end
  return raw
end
```

## 6. Object-oriented style: composition over inheritance

Lua has no classes or inheritance by default. The modern "trait-like" style is **composition with metatables / mixins** — the same idea as traits.

- Build objects as tables that *compose* behavior: mix capability tables into an object (`for k, v in pairs(mixin) do obj[k] = v end`) or use metatables (`__index`) pointing at a shared behavior table. "Has a" over "is a".
- With `lua-oo` style classes (`class()` from classic libs), keep inheritance shallow; prefer composing mixins.
- If a module uses object composition, list the design patterns you applied (Strategy, Factory, Observer, ...) in the file's top `---` header comment.

```lua
--- Patterns used: Strategy, Dependency Injection (composition).

local RetryPolicy = {} -- the "trait": a table of behavior
RetryPolicy.__index = RetryPolicy
function RetryPolicy:before_retry(attempt)
  vim.wait(1000 * 2 ^ attempt)
end

local HttpClient = { retry = nil } -- composed, not inherited
HttpClient.__index = HttpClient
function HttpClient.new(retry_policy)
  return setmetatable({ retry = retry_policy }, HttpClient)
end
```
