# Phoenix JSON API

## Use this skill when

- The change involves JSON controllers, API response shapes, error payloads, serialization, or API contracts.
- You are adding or changing API routes, versioned endpoints, or token-authenticated API flows.
- You need to preserve or intentionally evolve an existing JSON contract.

## Do not use this skill when

- The change is only about browser controllers, HTML flows, or LiveView interactions.
- The task is mainly about internal context logic with no API contract impact.
- The work is only about generic routing or plug wiring without JSON behavior.

## Workflow

- Identify the existing contract first and preserve it unless the task explicitly changes it.
- Keep API routes and pipelines separate from browser behavior and session-oriented assumptions.
- Delegate business work to contexts and centralize error shaping so JSON responses stay consistent.
- Keep collection endpoints bounded and make pagination behavior explicit when relevant.
- Update serializers, fallback behavior, and OpenAPI-related artifacts together when the contract changes.

## Checklist

- Response shape is consistent with existing API conventions.
- Status codes and error payloads are explicit and stable.
- Collections are not returned unbounded by accident.
- API authentication and authorization stay separate from browser session behavior.
- HTML, flashes, and browser redirects were not mixed into JSON handlers.

## Validation

- Exercise the endpoint with request tests that assert status, JSON shape, and error payloads.
- Validate contract-sensitive changes wherever the project keeps API snapshots or schema docs.
- Run broader validation after the API behavior is stable.
