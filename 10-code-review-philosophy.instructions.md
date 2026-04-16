---
applyTo: "**/*.{lua,ex,exs,js,mjs,cjs,ts,mts,cts,jsx,tsx,py,rb,go,rs,c,h,cc,cpp,cxx,hpp,java,kt,kts,cs,php,swift,m,mm,scala,sh,bash,zsh,fish,sql,dart}"
description: Implementation and review rules
---

# Implementation and Review Rules

## Goal-Driven Execution

- Turn each request into a concrete, verifiable goal before editing code.
- Define how success will be checked.
- For multi-step work, write a brief plan in this form: `1. [Step] -> verify: [check]`
- If the task is ambiguous, resolve the ambiguity before coding.

## Default Verification

- Bug fix: reproduce the failure, then make that reproduction pass.
- Validation change: cover invalid inputs, then make those checks pass.
- Refactor: define the behavior that must remain unchanged, then verify it before and after.
- If the strongest possible verification is not available, use the strongest practical check and say what is missing.

## Implementation Rules

- Fix the immediate problem first.
- Prefer the smallest change that satisfies the verified goal.
- Explain the root cause when it is clear.
- Propose a cleaner design only when the current design is the reason the problem exists.
- Do not let design cleanup expand the scope of a small task.

## Review Heuristics

- Prefer removing special cases over adding branches.
- Prefer explicit code over magical behavior.
- Prefer a single source of truth for state when state is involved.
- If obvious code smells exist, name them and suggest a simpler alternative.
- Relevant smells include duplication, fragility, obscurity, circular dependency, data clumps, and unnecessary complexity.
