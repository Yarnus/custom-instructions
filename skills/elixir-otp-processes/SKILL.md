# Elixir OTP Processes

## Use this skill when

- The change involves `GenServer`, `Supervisor`, `Task`, `Agent`, `Registry`, process messaging, or supervision trees.
- You need to decide whether work should live in a process, a task, or a plain function.
- You are designing runtime state, coordination, or failure recovery behavior.

## Do not use this skill when

- A simple function, context call, or database-backed workflow is enough.
- The work is durable background execution that belongs in a job system.
- The change is mainly about HTTP, templates, or Ecto data modeling.

## Workflow

- First decide whether OTP is actually needed or whether a plain function or persisted workflow is simpler.
- Define the process responsibility narrowly and keep its public API explicit.
- Choose supervision before implementation; long-running processes should start under a supervisor, not ad hoc.
- Keep `init/1` fast and move expensive startup work to `handle_continue/2` or a supervised follow-up step.
- Use `call` for request-reply, `cast` for fire-and-forget, and `handle_info/2` for external messages and timers.

## Checklist

- Process ownership and restart behavior are explicit.
- Public API wraps raw `GenServer` calls.
- State shape is small, purposeful, and recoverable.
- Timeouts, message contracts, and naming strategy are deliberate.
- No unsupervised long-running process was introduced without a strong reason.

## Validation

- Exercise the public API, not direct callback functions.
- Verify crash and restart expectations where failure handling matters.
- If runtime behavior depends on concurrency or mailboxes, test the specific edge case that motivated the process.
