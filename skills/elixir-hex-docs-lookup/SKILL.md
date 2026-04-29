# Elixir Hex Docs Lookup

## Use this skill when

- You are unsure about a dependency API, option, callback, or return shape.
- You need to confirm how a package is already used in the current project.
- You need examples from installed dependencies without inventing an API.

## Do not use this skill when

- The question is about app-specific business logic rather than a library or dependency.
- The current project already has a clear local pattern and no API uncertainty remains.
- External web lookup is the only possible path and the task does not require it.

## Workflow

- Start with existing project usage and prefer the exact local pattern already in the repo.
- Check `mix.exs`, `mix.lock`, and the current call sites to confirm which package and version are actually in use.
- Inspect installed dependency source and docs under `deps/` before assuming package behavior.
- If local docs are sparse, inspect module docs, types, callbacks, and tests in the dependency source.
- If the API is still unclear, report the uncertainty instead of guessing or inventing functions.

## Checklist

- Package name and version identified from the project.
- Existing project usage inspected before proposing a new pattern.
- Suggested API matches real dependency code or docs already available locally.
- Return types, options, and callback contracts are stated only when verified.
- No invented module, function, or option names.

## Validation

- Verify the proposed usage against at least one real local source:
  - current project code
  - installed dependency docs
  - installed dependency source
- If the change depends on the lookup result, follow with the relevant project validation checks after editing.
