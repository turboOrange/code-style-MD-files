# OCaml Code Style

Drop this file in a project (e.g. `STYLE.md` or `doc/style.md`) and tell your LLM to follow it.
This ports a language-agnostic style to OCaml's idioms.
**Target language version:** OCaml 5.3 — most recent stable at time of writing.

## 1. Documentation

- Document every module, type, and function with doc comments (`(** ... *)`), valid for odoc, including `{!...}` links and `@param`/`@return`/`@raise`.
- Module doc: responsibility + invariants. Type doc: meaning + valid states. Function doc: purpose + contract — arguments, return value, raised exceptions, side effects.
- Inline comments only for essential *why*. Never leave stale doc comments or commented-out code.

```ocaml
(** Order pricing.
    Invariant: every total is an integer number of cents, never a float. *)

(** Apply a percentage discount to a total.
    @param total_cents non-negative amount in cents
    @param discount_percent value within 0-100
    @return the discounted amount in cents, never negative
    @raise Invalid_argument if discount_percent is outside 0-100 *)
let apply_discount total_cents discount_percent =
  if discount_percent < 0 || discount_percent > 100 then
    invalid_arg "discount_percent must be within 0-100";
  total_cents * (100 - discount_percent) / 100
```

## 2. Decomposition and naming

- Split procedures into small local functions (`let parse_raw_items raw = ... in`) or module-level functions named after the step they perform, even if used once. Keep the public API minimal via an explicit `.mli` interface.
- One responsibility per function; intention-revealing snake_case names; no unnecessary abbreviations.
- Never exceed two levels of nesting. Extract a function, use guard-style pattern matching / early `match` arms, or a pipeline (`List.map`, `|>`, `Option.bind`).

```ocaml
let parse_raw_items raw = ...
let validate_items items = ...
let deduplicate items = ...

let load_items raw =
  raw |> parse_raw_items |> validate_items |> deduplicate
```

## 3. Functional style

- OCaml is functional by default: prefer immutable values (`let`), declarative combinators: `List.map`, `List.filter`, `List.fold_left`, `List.concat_map`, and the pipe operator `|>`.
- Transform collections instead of loops with `ref` mutation.
- Use explicit recursion or a `for` loop only when genuinely clearer. Correctness and readability beat dogma.

```ocaml
let adult_names people =
  people |> List.filter (fun p -> p.age >= 18) |> List.map (fun p -> p.name)

let total items =
  List.fold_left (fun sum item -> sum + item.price * item.quantity) 0 items
```

## 4. Branching

- Branch on variants with an exhaustive `match` — OCaml warns (and with `--warn-error` errors) on non-exhaustive matches. Never use if/else chains on a variant type.
- Do not add a catch-all `_ ->` arm that silently hides internal states; handle each constructor explicitly. At external boundaries, parse unknown values explicitly (a `parse_status : string -> status option` or `result`), never silently default invalid input.

```ocaml
type status = Pending | Shipped | Delivered

let describe = function
  | Pending -> "waiting to ship"
  | Shipped -> "on the way"
  | Delivered -> "arrived"
(* exhaustive: adding a constructor triggers a non-exhaustive match warning *)
```

## 5. Finite states and data boundaries

- Represent closed sets as variant types (`type status = Pending | ...`), optionally polymorphic variants (`` `Pending ``) for small sets. Never free-form strings/ints for state, and never boolean clusters for one state — one `status` field of the variant type.
- Parse and validate external data at the boundary (a `parse_status : string -> (status, string) result`), pass typed values inward. Preserve the wire format at the edge: raw strings/JSON at the boundary, domain variants inside.
- Make invalid states unrepresentable: private types (`type t = private ...`) with validating smart constructors in the `.mli`.

```ocaml
type status = Pending | Shipped | Delivered

let parse_status = function
  | "pending" -> Ok Pending
  | "shipped" -> Ok Shipped
  | "delivered" -> Ok Delivered
  | other -> Error (Printf.sprintf "unknown status: %s" other)
```

## 6. Object-oriented style: composition over inheritance

OCaml has objects and inheritance, but the modern idiomatic style is **composition over inheritance** — modules and first-class functions are OCaml's trait-like units.

- Prefer "has a" over "is a": compose modules with `include`/`open` of small single-purpose modules, or pass capabilities as function arguments / record fields. Keep object hierarchies to one level, and only when subtyping is truly needed.
- Share behavior with module types (`module type RETRY_POLICY = sig ... end`) — OCaml's structural interfaces/traits.
- If a module uses object/module-based design, list the design patterns you applied (Strategy, Factory, Repository, ...) in the file's top `(** ... *)` header comment.

```ocaml
(** Patterns used: Strategy (module type), Dependency Injection (functor arg). *)

module type RETRY_POLICY = sig
  val before_retry : int -> unit
end

module SleepBackoff : RETRY_POLICY = struct
  let before_retry attempt = Thread.delay (2.0 ** float_of_int attempt)
end

module MakeHttpClient (Retry : RETRY_POLICY) = struct
  let get url = Retry.before_retry 0; (* ... *) url
end
```
