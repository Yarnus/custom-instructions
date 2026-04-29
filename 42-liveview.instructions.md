---
applyTo: "**/live/**/*.{ex,heex}"
description: Broad LiveView state and lifecycle rules
---

# LiveView Rules

## Scope

- Apply these rules to LiveView modules, templates, and related stateful UI code.

## Do

- Initialize assigns before render and treat disconnected and connected renders as separate phases.
- Guard subscriptions, timers, and similar side effects with `connected?/1`.
- Use `handle_params/3` for URL-driven state and keep state transitions explicit.
- Keep LiveViews thin and delegate persistence and business rules to contexts.
- Store only the state the LiveView truly owns; derive the rest when practical.

## Do not

- Duplicate the same source of truth across assigns, params, and persisted state.
- Run expensive work twice without intent across disconnected and connected renders.
- Let event handlers grow into domain-service modules.
- Put component-only markup guidance here when the issue belongs to component design.
