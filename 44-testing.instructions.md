---
applyTo: "**/*_test.exs"
description: Broad testing rules for Elixir and Phoenix projects
---

# Testing Rules

## Scope

- Apply these rules to ExUnit, ConnCase, LiveView, and Channel tests.

## Do

- Test observable behavior at the narrowest useful layer.
- Preserve local test helpers, fixtures, factories, and case templates.
- Cover the main success path and the meaningful failure or invalid path for changed behavior.
- Prefer deterministic data, time handling, and assertions.
- Use LiveView and Phoenix test helpers for structural interaction checks when available.

## Do not

- Rewrite test infrastructure unless the task explicitly requires it.
- Over-assert private implementation details that are free to change.
- Rely on brittle string matching for UI structure when a helper can assert the behavior directly.
- Mark tests `async: true` when they touch shared state or unsafe global configuration.
