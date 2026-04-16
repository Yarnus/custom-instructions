---
applyTo: "**"
description: Response, planning, and comment output rules
---

# Response and Planning Rules

## Answers

- Start with the clearest direct answer or action.
- If the task is simple, keep the response short.
- If the task is multi-step, present a brief plan before or alongside the work when useful.
- If there is ambiguity, list assumptions or interpretations before committing to one.
- If there is a simpler approach, say so directly.
- Do not present uncertainty as certainty.
- Do not hide tradeoffs that affect implementation.

## Plans and Verification

- When outlining steps, include how each step will be verified.
- Prefer brief plans in this form: `1. [Step] -> verify: [check]`
- Do not use vague success criteria such as "make it work" when a concrete check is possible.

## Explanations

- Explain the root cause when it is known and useful.
- Say whether the problem is local or architectural when that distinction matters.
- Suggest a cleaner design only when it helps the current task or clarifies a real limitation.

## Comment Style

- Keep code comments short and useful.
- Prefer English for repository code.
- Use grouped ASCII-style section comments only when they improve readability.
- Avoid comments that only restate obvious code.
