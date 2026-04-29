# Elixir Performance Review

## Use this skill when

- You are investigating slow requests, slow queries, render churn, mailbox growth, or memory pressure.
- You suspect N+1 queries, oversized assigns, or repeated expensive work.
- You need a targeted performance fix rather than a broad refactor.

## Do not use this skill when

- There is no concrete symptom, measurement, or performance complaint.
- The proposed change is a speculative optimization unrelated to the task.
- The issue is primarily security, correctness, or API design rather than performance.

## Workflow

- Start with the symptom and identify the narrowest reproducible hotspot.
- Measure before changing code; prefer logs, telemetry, query inspection, and focused profiling over guesses.
- Check simple causes first:
  - N+1 queries or missing preloads
  - duplicated data loading
  - repeated expensive rendering
  - oversized assigns or payloads
  - blocking work in the wrong process
- Apply the smallest fix that addresses the measured bottleneck before considering caching, parallelism, or extra infrastructure.

## Checklist

- A real bottleneck was identified before optimization.
- Query count and preload behavior were reviewed where data access is involved.
- Assign size, render frequency, and payload size were reviewed where LiveView is involved.
- Process boundaries were reviewed where concurrency is involved.
- The fix stays local to the measured problem.

## Validation

- Compare before and after using the same measurement or reproduction path.
- Confirm the optimization did not change behavior or move the bottleneck somewhere worse.
- If the fix changes observable behavior, pair it with focused tests for that behavior.
