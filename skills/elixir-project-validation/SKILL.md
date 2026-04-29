# Elixir Project Validation

## Use this skill when

- You have finished or nearly finished an Elixir or Phoenix change.
- You need a consistent validation pass before handoff, commit, or review.
- You need to decide which optional project checks are relevant.

## Do not use this skill when

- You are still exploring APIs or design options and the code is not ready to validate.
- The task is limited to documentation or non-Elixir files.
- You need domain-specific implementation guidance rather than a validation pass.

## Workflow

- If the project clearly documents a single validation command, prefer that command as the source of truth.
- Otherwise start with `mix format --check-formatted` and `mix compile --warnings-as-errors`.
- Run the narrowest relevant tests while iterating, then run `mix test` before final handoff when practical.
- Add optional checks only when the dependency or tool is present in the project:
  - Credo
  - Sobelow
  - Dialyzer
  - `mix_audit`

## Checklist

- Validation path chosen intentionally:
  - the project’s documented command
  - or the default mix sequence in this skill
- Commands actually run are reported explicitly.
- Optional checks chosen from installed project tools only.
- Failures are reported with the exact command and the relevant file or module.
- Validation scope matches the actual change size.

## Validation

- Prefer this default order when the project does not define its own command:
  - `mix format --check-formatted`
  - `mix compile --warnings-as-errors`
  - narrow relevant tests while iterating
  - `mix test`
- Run Credo only if configured in the project.
- Run Sobelow only if configured in the project.
- Run Dialyzer only if configured in the project.
- Run the project's Mix Audit task only if `mix_audit` is configured in the project.
- Do not claim a check passed unless you actually ran it.
