# Phoenix Security Review

## Use this skill when

- You are reviewing security-sensitive changes across auth, authorization, params, redirects, sessions, uploads, SQL, XSS, CSRF, logging, or external input.
- The task crosses a trust boundary or changes how user input becomes stored data, rendered output, or privileged action.
- You need a concrete risk-focused review instead of general implementation advice.

## Do not use this skill when

- The task is a normal feature edit with no meaningful trust-boundary change.
- You only need generic testing or validation guidance.
- The work is a library API lookup rather than a security-sensitive code review.

## Workflow

- Review only the changed paths and their immediate trust boundaries first.
- Check how identity, permissions, params, redirects, uploads, queries, and rendering interact in the changed code.
- Look for concrete Phoenix and Elixir failure modes:
  - atom creation from user input
  - SQL interpolation
  - unescaped or unsanitized HTML
  - open redirects
  - missing server-side authorization
  - leaked secrets in logs
  - unsafe token comparison
- Prefer a short list of real risks over a long generic checklist.

## Checklist

- Authentication and authorization are enforced on the server.
- User input does not become atoms, SQL fragments, file paths, or redirects unsafely.
- Rendered HTML and JSON do not expose sensitive data unexpectedly.
- Upload validation and cleanup remain explicit.
- Logs, telemetry, and error paths avoid secrets and tokens.

## Validation

- Add or update negative tests for the concrete risk being addressed when practical.
- Run project security tooling only if it exists in the project and is relevant to the change.
- Report residual risk clearly when a stronger security check was not available.
