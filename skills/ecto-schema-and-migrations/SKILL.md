# Ecto Schema and Migrations

## Use this skill when

- The change touches schemas, changesets, queries, migrations, constraints, transactions, or context-owned data access.
- You need to keep database structure and Ecto code aligned.
- You are introducing or changing associations, indexes, or data invariants.

## Do not use this skill when

- The task is only about rendering, routing, or component markup.
- The change is limited to test wiring without Ecto behavior changes.
- The work is primarily OTP process design rather than data modeling.

## Workflow

- Identify the owning context, then keep schema, migration, and context API changes consistent.
- Put input casting and validation in changesets, and put durable invariants in the database when appropriate.
- Use explicit queries and preloads instead of relying on accidental association access.
- Use transactions for multi-step writes or state transitions that must remain consistent.
- Keep `Repo` usage in contexts unless the codebase already establishes a different boundary.

## Checklist

- Types, nullability, defaults, and constraints align between schema and migration.
- Changesets expose useful errors for constraint-backed failures.
- Foreign keys and frequently filtered columns have the indexes the change requires.
- Association behavior is explicit about preload, `cast_assoc`, or transaction boundaries.
- UI behavior was not pushed into schemas or changesets.

## Validation

- Run the relevant migration and rollback path when the task changes database structure.
- Exercise the context API that owns the data change, not only the schema helper.
- Follow with project validation once the data-layer change is ready.
