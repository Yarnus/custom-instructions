# Phoenix Background Jobs

## Use this skill when

- The change involves Oban or a project-specific background job system.
- You are designing async workflows, retries, scheduling, uniqueness, or idempotent workers.
- You need to decide what work should leave the request path.

## Do not use this skill when

- The task is about in-memory OTP processes rather than durable jobs.
- The work must complete inside the request transaction to preserve correctness.
- The change is only about controllers or LiveViews that enqueue nothing.

## Workflow

- Decide whether the work is safe to run asynchronously and whether it must survive process restarts.
- Keep enqueueing at a clear boundary such as a context or service that owns the business action.
- Make job args serializable, stable, and small; prefer identifiers over full payloads.
- Design retries, uniqueness, and idempotency before writing the worker body.
- Keep side effects and failure classification explicit so retries behave predictably.

## Checklist

- Job args are durable and version-tolerant enough for retries.
- The worker is idempotent where duplicate execution is possible.
- Queue, attempts, scheduling, and uniqueness behavior are explicit.
- Work that must stay inside a DB transaction was not moved into a job accidentally.
- The job boundary still preserves clear ownership in the domain layer.

## Validation

- Test enqueue behavior and the worker path that changed.
- Verify retry or uniqueness behavior when the task depends on it.
- Run broader project validation after the async flow is stable.
