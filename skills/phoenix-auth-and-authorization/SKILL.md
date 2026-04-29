# Phoenix Auth and Authorization

## Use this skill when

- The change involves authentication, authorization, sessions, plugs, scopes, policies, or permission checks.
- You are touching generated auth code, LiveView auth boundaries, or role-based access rules.
- You need to decide where access should be enforced.

## Do not use this skill when

- The task is only about generic controller wiring with no auth impact.
- The change is limited to UI presentation with no trust boundary.
- The work is mainly a broad security review across many subsystems.

## Workflow

- Separate authentication from authorization before editing:
  - authentication decides who the actor is
  - authorization decides what the actor may do
- Keep authentication at clear entry points such as plugs, `on_mount`, socket connect, or token verification.
- Keep authorization close to the action boundary and prefer scoped context functions or policy modules for non-trivial rules.
- Preserve generated auth structure unless the task requires a deliberate extension.
- Reject client-provided identity or ownership claims and derive them from the authenticated scope.

## Checklist

- Identity loading and permission checks are not conflated.
- Unauthorized paths return the project’s expected redirect or error behavior.
- Ownership and scope checks happen on the server.
- Query scoping or policy checks protect resource access, not just UI visibility.
- Session, token, or scope handling follows local project conventions.

## Validation

- Test both authorized and unauthorized paths for changed behavior.
- Verify redirects, halts, or error payloads at the actual boundary where access is enforced.
- If the change is security-sensitive, follow with the security review skill.
