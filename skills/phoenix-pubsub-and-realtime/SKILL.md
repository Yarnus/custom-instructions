# Phoenix PubSub and Realtime

## Use this skill when

- The change uses `Phoenix.PubSub`, broadcasts, subscriptions, cross-LiveView updates, or presence-like realtime updates.
- You need to propagate domain events to running processes.
- You are defining topic names or broadcast payloads.

## Do not use this skill when

- The change requires a WebSocket API contract that belongs in Channels.
- The feature needs durable state rather than ephemeral fan-out.
- The issue is only local UI state with no cross-process updates.

## Workflow

- Confirm PubSub is the right tool for ephemeral propagation and not a substitute for persistence.
- Define topic names before wiring subscriptions so they stay stable and readable.
- Broadcast from the owning context or domain boundary, not from a LiveView callback when avoidable.
- Subscribe at the right lifecycle point for the receiving process.
- Keep payloads small and focused on the information subscribers actually need.

## Checklist

- Topic naming is explicit and consistent.
- Subscriptions happen once per process lifecycle, not accidentally multiple times.
- Broadcast payloads are minimal and version-tolerant enough for current consumers.
- Durable state changes are persisted outside PubSub.
- Consumer updates are intentional and do not assume ordering that PubSub does not guarantee.

## Validation

- Trigger the owning domain action and verify subscribers react correctly.
- Confirm reconnects or remounts do not create duplicate subscriptions.
- If the consumer is a LiveView, verify the `handle_info/2` path that applies the update.
