# Phoenix Channels

## Use this skill when

- The change involves sockets, channel joins, `handle_in`, pushes, broadcasts, or Presence in a Channel-based flow.
- You need a WebSocket API for clients outside standard LiveView behavior.
- You are defining topic authorization or socket identity.

## Do not use this skill when

- The task is ordinary LiveView interactivity rather than Channel transport.
- PubSub alone is enough and no client socket contract is changing.
- The issue is only about controller or JSON HTTP endpoints.

## Workflow

- Confirm a Channel is actually needed instead of LiveView or plain PubSub.
- Authenticate at socket connect and authorize at join before exposing topic state.
- Keep channel modules thin and delegate business work to contexts or services.
- Make the client event contract explicit: input shape, reply shape, and broadcast shape.
- Keep socket assigns small and derived from trusted authentication data.

## Checklist

- `connect/3` and `join/3` both enforce the right trust boundaries.
- Topic names and authorization rules are explicit.
- `handle_in` replies are intentional and observable by the client.
- Presence is used only when connection tracking is actually needed.
- Channel code does not absorb domain logic for convenience.

## Validation

- Test successful join, rejected join, and at least one changed event path.
- Verify reply and broadcast payloads for the changed contract.
- Confirm the socket carries only the assigns the Channel truly needs.
