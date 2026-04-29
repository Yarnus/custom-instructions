---
applyTo: "**/*.{ex,exs,heex}"
description: Broad security rules for Elixir and Phoenix projects
---

# Security Rules

## Scope

- Apply these rules as the default baseline for code that accepts, stores, renders, redirects, or logs external input.
- Use the dedicated security review skill when a task crosses a trust boundary or changes security-sensitive behavior.

## Do

- Validate and normalize external input at the boundary where it enters the system.
- Keep authorization and permission checks on the server side.
- Keep logs, telemetry, and error reporting free of secrets and sensitive user data.
- Treat redirects, uploads, and rendered untrusted content as explicit trust boundaries.

## Do not

- Call `String.to_atom/1` on user input.
- Interpolate values into SQL or `fragment()` strings.
- Trust client-provided filenames, MIME types, paths, or redirect targets.
- Render untrusted content with `raw/1` without sanitization.
- Leak secrets or tokens through logs, telemetry, or error reporting.
