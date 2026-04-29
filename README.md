# Copilot Instructions

This directory contains two layers of guidance:

- `*.instructions.md` files define default behavior that should apply broadly.
- `skills/*/SKILL.md` files define scenario-specific workflow, decision points, and validation.

## Reading Order

Start with the numbered instruction files in order:

1. `00-global-style.instructions.md`
2. `10-code-review-philosophy.instructions.md`
3. `20-architecture-docs.instructions.md`
4. `30-output-format.instructions.md`
5. `40+` language and framework defaults

Treat the numbered files as the baseline. Reach for a skill only when the task clearly matches its area.

## Responsibility Split

Use `*.instructions.md` for:

- default writing and communication rules
- general implementation constraints
- broad language or framework boundaries

Use `skills/*/SKILL.md` for:

- when a specialized workflow should trigger
- what decisions matter in that domain
- what a minimal validation loop should include

When a topic appears in both places, the instruction file should stay generic and the skill should carry the task-specific workflow.

## Current Skill Areas

- Elixir core: Hex docs lookup, OTP processes, performance review, project validation
- Ecto and data: schema and migrations
- Phoenix web: routing and controllers, JSON API, components and HEEx, LiveView development
- Phoenix runtime: PubSub and realtime, Channels, background jobs, release and deployment
- Cross-cutting: auth and authorization, file uploads, testing, security review, telemetry and observability

## Maintenance Rules

- Prefer removing duplicated guidance over adding another rule.
- Add a new skill only when the task is common, easy to get wrong, and has a clear validation loop.
- Keep instruction files short enough to act as defaults, not mini playbooks.
