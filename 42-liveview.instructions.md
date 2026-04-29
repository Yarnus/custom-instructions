---
applyTo: "**/live/**/*.{ex,heex}"
description: Broad LiveView state and lifecycle rules
---

# LiveView Rules

## Scope

- Apply these rules as the default baseline for LiveView modules, templates, and related stateful UI code.
- Use the dedicated LiveView or component skill when the task needs lifecycle or component-specific workflow.

## Do

- Keep one clear source of truth for state the LiveView owns.
- Initialize render-safe assigns before they are read.
- Separate URL-driven state from connected-only side effects.
- Keep LiveViews thin and delegate persistence and business rules to contexts.
- Store only the state the LiveView truly owns; derive the rest when practical.

## Do not

- Duplicate the same source of truth across assigns, params, and persisted state.
- Let event handlers grow into domain-service modules.
- Run connected-only or expensive work twice without intent.
- Put component-only markup guidance here when the issue belongs to component design.
