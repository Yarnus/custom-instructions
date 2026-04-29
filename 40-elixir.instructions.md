---
applyTo: "**/*.{ex,exs}"
description: Broad Elixir rules for Phoenix projects
---

# Elixir Rules

## Scope

- Apply these rules to general Elixir code in Phoenix projects.

## Do

- Prefer pattern matching, guards, and multi-clause functions over nested conditionals.
- Use tagged tuples for fallible operations and `with` for linear error-aware flows.
- Use the pipe operator for clear, left-to-right transformations.
- Add `@impl true` to behaviour and framework callbacks.
- Keep public module APIs explicit and keep naming idiomatic with `?` and `!`.

## Do not

- Use exceptions for expected control flow.
- Introduce macros, processes, or metaprogramming when plain functions are enough.
- Hide side effects inside helpers with unclear names or return shapes.
- Nest `if` and `else` chains where pattern matching or `case` is clearer.
