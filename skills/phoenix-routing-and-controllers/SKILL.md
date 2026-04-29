# Phoenix Routing and Controllers

## Use this skill when

- The change touches routers, scopes, pipelines, plugs, controllers, params, redirects, or browser flows.
- You need to place a feature on the browser side rather than in the API stack.
- You are adjusting boundaries between routing, plugs, and context calls.

## Do not use this skill when

- The work is specifically about JSON API response contracts.
- The task is mostly LiveView lifecycle or HEEx composition.
- The change is a pure Ecto or background job concern.

## Workflow

- Decide which pipeline and scope own the request before changing routes or plugs.
- Keep controller actions thin: parse params, call the owning context, then render or redirect consistently.
- Preserve existing plug order and route conventions unless the task changes them directly.
- Keep browser-specific concerns such as flashes, redirects, and sessions out of API-only code paths.
- Use explicit parameter handling and avoid pushing request parsing deep into the domain layer.

## Checklist

- Route placement matches the existing browser or authenticated flow.
- Controller actions delegate business logic instead of embedding it.
- Redirects and rendered responses follow the local conventions.
- Params are validated or normalized at the boundary that receives them.
- Direct `Repo` access was not introduced casually into controllers.

## Validation

- Exercise the route and controller through focused request or ConnCase tests when behavior changed.
- Confirm plugs, redirects, and status codes still match the intended browser flow.
- If the same feature also has an API surface, review that separately with the JSON API skill.
