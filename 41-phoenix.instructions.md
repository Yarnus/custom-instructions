---
applyTo: "**/*.{ex,exs,heex}"
description: Broad Phoenix application structure and web-layer rules
---

# Phoenix Rules

## Scope

- Apply these rules as the default baseline for Phoenix web-layer code.
- Use a dedicated skill when the task is specifically about routing, JSON API, auth, components, or LiveView behavior.

## Do

- Keep controllers, LiveViews, channels, and related web modules thin.
- Push business rules into contexts or other domain-owned modules already established by the app.
- Preserve existing router, pipeline, plug, and endpoint conventions unless the task changes them.
- Keep browser, API, realtime, and background-work boundaries explicit.
- Keep side effects near clear ownership boundaries such as contexts, jobs, and supervised processes.

## Do not

- Reach for `Repo` directly from the web layer unless the codebase already treats that as the local convention.
- Move domain logic into controllers, templates, components, or channels for convenience.
- Blur browser and API behavior in the same code path without a clear local convention.
- Rewrite generated Phoenix structure only to match a preference.
