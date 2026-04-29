# Phoenix LiveView Development

## Use this skill when

- The change involves LiveView lifecycle, events, assigns, streams, forms, navigation, or state management.
- You need to decide what belongs in `mount/3`, `handle_params/3`, `handle_event/3`, or `handle_info/2`.
- You are updating a stateful Phoenix UI that talks to contexts.

## Do not use this skill when

- The work is only about reusable component markup or HEEx composition.
- The change is a plain controller or JSON API flow with no LiveView behavior.
- The task is mainly about background jobs or database modeling.

## Workflow

- Start by identifying the source of truth for the state the LiveView needs.
- Initialize render-safe assigns early and separate URL-driven state from connected-only side effects.
- Guard subscriptions, timers, and similar side effects with `connected?/1`.
- Keep event handlers focused on validation, delegation, and UI state transitions; send business work to contexts.
- Prefer streams or targeted updates when large collections change incrementally.

## Checklist

- Assigns used in render are initialized before access.
- URL state lives in params and `handle_params/3` when appropriate.
- Connected-only work is not run blindly during disconnected render.
- Errors are surfaced intentionally through forms, flashes, or explicit assigns.
- The LiveView does not own business logic that belongs in a context.

## Validation

- Exercise the changed user flow through LiveView tests when practical.
- Verify both the disconnected render path and the connected interaction path for lifecycle-sensitive changes.
- If reusable component behavior changed too, review it with the component skill as well.
