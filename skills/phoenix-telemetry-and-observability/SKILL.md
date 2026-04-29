# Phoenix Telemetry and Observability

## Use this skill when

- The change involves telemetry events, metrics, structured logging, tracing, or operational visibility.
- You are instrumenting slow paths, failures, or important lifecycle events.
- You need to review log and metric usefulness for production support.

## Do not use this skill when

- The task is only about fixing business logic with no observability concern.
- You only need a broad performance investigation without instrumentation changes.
- The change is a general security audit rather than logging or telemetry design.

## Workflow

- Start from the operational question you need to answer and add only the instrumentation needed to answer it.
- Prefer existing framework and library signals before inventing custom events.
- Use structured logs and stable telemetry event names with low-cardinality metadata.
- Attach handlers and configuration at stable application boundaries, not ad hoc in restartable modules.
- Keep sensitive data out of logs, metadata, and traces.

## Checklist

- Event names and log messages are consistent and actionable.
- Metadata is useful for correlation without exploding cardinality.
- Existing Phoenix, Ecto, or job-system telemetry is reused where possible.
- Sensitive fields are excluded or redacted.
- Debug-level noise is not introduced into production paths casually.

## Validation

- Trigger the instrumented path and inspect the resulting log or telemetry output.
- Verify handlers do not attach repeatedly or duplicate events unexpectedly.
- If observability was added for a performance or failure issue, confirm it answers the original question.
