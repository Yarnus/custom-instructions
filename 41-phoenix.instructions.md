---
applyTo: "**/*.{ex,exs,heex}"
description: Broad Phoenix application structure and web-layer rules
---

# Phoenix Rules

## Scope

- Apply these rules to Phoenix web applications, including browser, API, and LiveView code.

## Do

- Keep controllers, LiveViews, and channels thin; push business rules into contexts.
- Preserve existing router, pipeline, plug, and endpoint conventions unless the task changes them.
- Keep browser and API boundaries explicit, including auth, params, and response handling.
- Prefer verified routes and framework helpers over hand-built paths.
- Keep side effects near clear boundaries such as contexts, jobs, and supervised processes.

## Do not

- Call `Repo` directly from the web layer unless the codebase already treats that as the local convention.
- Mix browser-style redirects, flashes, or HTML responses into JSON API flows.
- Move domain logic into templates, components, or controllers for convenience.
- Rewrite generated Phoenix structure only to match a preference.
