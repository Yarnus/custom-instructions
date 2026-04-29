---
applyTo: "**/*.{ex,exs,heex}"
description: Broad security rules for Elixir and Phoenix projects
---

# Security Rules

## Scope

- Apply these rules to code that accepts, stores, renders, redirects, or logs external input.

## Do

- Validate and normalize external input at the boundary where it enters the system.
- Prefer parameterized queries, verified routes, allowlists, and secure comparisons.
- Keep logs, telemetry, and error reporting free of secrets and sensitive user data.
- Validate file type, size, and lifecycle on the server for uploads.
- Keep authorization and permission checks on the server side.

## Do not

- Call `String.to_atom/1` on user input.
- Interpolate values into SQL or `fragment()` strings.
- Trust client-provided filenames, MIME types, paths, or redirect targets.
- Render untrusted content with `raw/1` without sanitization.
- Disable browser security protections casually to work around a local issue.
