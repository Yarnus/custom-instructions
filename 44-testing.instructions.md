---
applyTo: "**/*_test.exs"
description: Broad testing rules for Elixir and Phoenix projects
---

# Testing Rules

## Scope

- Apply these rules as the default baseline for Elixir and Phoenix tests.
- Use the dedicated testing skill when choosing a test layer or designing new coverage.

## Do

- Test observable behavior at the narrowest useful layer.
- Preserve local test helpers, fixtures, factories, and case templates.
- Cover the main success path and the most meaningful failure, invalid, or unauthorized path for changed behavior.
- Prefer deterministic data, time handling, and assertions.

## Do not

- Rewrite test infrastructure unless the task explicitly requires it.
- Over-assert private implementation details that are free to change.
- Rely on brittle string matching when a stronger behavior-level assertion is available.
- Mark tests `async: true` when they touch shared state or unsafe global configuration.
