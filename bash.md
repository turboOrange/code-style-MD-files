# Bash Code Style

Drop this file in a project (e.g. `STYLE.md` or `doc/style.md`) and tell your LLM to follow it.
This ports a language-agnostic style to Bash (4+) idioms. Start every script with `set -euo pipefail`.
**Target language version:** Bash 5.3 — most recent stable at time of writing.

## 1. Documentation

- Document every script and function with `#` comments directly above the definition: script header = responsibility + invariants; function comment = purpose + contract — args (`$1`, `$2`...), return/exit codes, side effects.
- Inline comments only for essential *why* (non-obvious flags, safety constraints). Never leave stale comments or commented-out code.

```bash
#!/usr/bin/env bash
set -euo pipefail

# Order pricing.
# Invariant: every total is an integer number of cents, never a float.

# Apply a percentage discount to a total.
# Args: $1 = total_cents (non-negative integer), $2 = discount_percent (0-100)
# Returns: discounted amount in cents on stdout.
# Exits: 2 if discount_percent is outside 0-100.
apply_discount() {
    local total_cents=$1 discount_percent=$2
    if (( discount_percent < 0 || discount_percent > 100 )); then
        echo "discount_percent must be within 0-100" >&2
        return 2
    fi
    echo $(( total_cents * (100 - discount_percent) / 100 ))
}
```

## 2. Decomposition and naming

- Split procedures into small functions named after the step they perform, even if used once. Keep the script's entry points minimal.
- One responsibility per function; intention-revealing snake_case names; `local` for all function variables; no unnecessary abbreviations.
- Never exceed two levels of nesting. Extract a function, use guard clauses / early returns, `case`, or pipelines (`mapfile`, `jq`, `xargs`).

```bash
parse_raw_items() { ...; }
validate_items() { ...; }
deduplicate() { ...; }

load_items() {
    deduplicate < <(validate_items < <(parse_raw_items "$1"))
}
```

## 3. Functional style

- Prefer pipelines and immutable-ish flow: command substitution captures output; avoid mutating global state; declare constants with `readonly`.
- Prefer declarative tools (`mapfile -t`, `jq`, `sort -u`, `xargs -n1`) over manual `while read` loops that build arrays.
- Use a plain `for`/`while` loop when genuinely clearer (early exit via `break`, multiple accumulators). Readability beats avoiding loops.

```bash
mapfile -t adult_names < <(jq -r '.[] | select(.age >= 18) | .name' <<< "$people_json")
```

## 4. Branching

- Branch on finite states with a `case` statement, never if/elif chains on raw strings. Make the `*)` arm an explicit error so unknown values are loud.
- At external boundaries, validate unknown strings with a parse function that fails on unknown input. Never silently map invalid input to a default.

```bash
parse_status() {
    case "$1" in
        pending)   echo pending ;;
        shipped)   echo shipped ;;
        delivered) echo delivered ;;
        *) echo "unknown status: $1" >&2; return 2 ;;
    esac
}

describe() {
    case "$1" in
        pending)   echo "waiting to ship" ;;
        shipped)   echo "on the way" ;;
        delivered) echo "arrived" ;;
        *) echo "unhandled status: $1" >&2; return 2 ;;
    esac
}
```

## 5. Finite states and data boundaries

- Represent closed sets as validated symbolic strings (validated by a `case` in a parse function) or keys of an associative array (`declare -A STATUS=([pending]=1 ...)`). Never unvalidated free-form strings for internal state, and never separate booleans for one state — use one `status` variable.
- Parse and validate external data at the boundary (parse functions that exit non-zero on unknown input), then pass typed values inward. Preserve the wire format at the edge: raw JSON/lines for I/O, parsed values inside.

```bash
declare -r -A STATUS_ALL=([pending]=1 [shipped]=1 [delivered]=1)

parse_status() {
    [[ -n "${STATUS_ALL[$1]:-}" ]] || { echo "unknown status: $1" >&2; return 2; }
    printf '%s' "$1"
}
```

## 6. Object-oriented style: composition over inheritance

Bash has no classes or inheritance. The "trait-like" modern style is **composing small sourced function libraries** — the same idea as traits.

- Model capabilities as small library files of functions (`lib/retry.sh`, `lib/http.sh`) and compose them by `source`-ing what you need and injecting dependencies as arguments. "Has a" over "is a".
- Keep one responsibility per library file; avoid giant god-scripts.
- If a script composes libraries in an object-like way, list the design patterns you applied (Strategy, Pipeline, ...) in the script's top `#` header comment.

```bash
#!/usr/bin/env bash
# Patterns used: Strategy (sourced retry lib), Dependency Injection (function args).
set -euo pipefail

source "$(dirname "$0")/lib/retry.sh"   # the "trait"

http_get_with_retry() {
    local url=$1
    retry_before_retry "$RETRY_ATTEMPT"   # composed behavior
    curl -sf "$url"
}
```
