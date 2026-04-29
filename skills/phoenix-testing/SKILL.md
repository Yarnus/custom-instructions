# Phoenix Testing

## Use this skill when

- The task requires adding or updating ExUnit, ConnCase, LiveViewTest, ChannelTest, fixtures, or factories.
- You need to choose the right Phoenix test layer for a behavior change.
- You are fixing or extending tests around contexts, controllers, LiveViews, or Channels.

## Do not use this skill when

- The task is only a final validation pass with no test design work.
- The change is documentation-only or outside the Elixir/Phoenix app.
- The issue is a broad security review rather than test strategy.

## Workflow

- Start from the changed observable behavior and choose the narrowest test layer that proves it.
- Reuse the project’s existing test cases, fixtures, setup helpers, and support modules.
- Cover the main success path and the meaningful failure, invalid, or unauthorized path.
- Prefer assertions that match how users or callers observe behavior, not how the implementation is internally structured.
- Keep test data deterministic and avoid unnecessary global state coupling.

## Checklist

- Test layer matches the behavior under change.
- Local fixture and helper conventions were preserved.
- Behavior-facing assertions cover the important branch or boundary.
- Time, randomness, and shared state are controlled well enough to avoid flakiness.
- Test infrastructure was not rewritten without a clear requirement.

## Validation

- Run the narrowest relevant test file or describe block while iterating.
- Run a broader related test pass before handoff when the change crosses boundaries.
- Finish with the project validation skill for the full final check set.
