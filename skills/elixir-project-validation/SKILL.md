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

- Run `mix format --check-formatted` first to catch formatting drift.
- Run `mix compile --warnings-as-errors` to surface compile issues and warnings that should block handoff.
- Run `mix test --stale` for a fast signal when iterating, then run `mix test` before final handoff when practical.
- If the project clearly documents an umbrella validation command, run it after the core checks instead of inventing a custom sequence.
- Add optional checks only when the dependency or tool is present in the project:
  - Credo
  - Sobelow
  - Dialyzer
  - `mix_audit`

## Checklist

- Core commands completed:
  - `mix format --check-formatted`
  - `mix compile --warnings-as-errors`
  - `mix test --stale`
  - `mix test`
- Optional checks chosen from installed project tools only.
- Failures are reported with the exact command and the relevant file or module.
- Validation scope matches the actual change size.

## Validation

- Prefer this order for a full pass:
  - `mix format --check-formatted`
  - `mix compile --warnings-as-errors`
  - `mix test --stale`
  - `mix test`
- Run Credo only if configured in the project.
- Run Sobelow only if configured in the project.
- Run Dialyzer only if configured in the project.
- Run the project's Mix Audit task only if `mix_audit` is configured in the project.
- Do not claim a check passed unless you actually ran it.
