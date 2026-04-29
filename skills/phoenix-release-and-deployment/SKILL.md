# Phoenix Release and Deployment

## Use this skill when

- The change affects releases, runtime config, environment variables, Docker, asset build order, or production readiness.
- You are changing deploy-time migrations, release commands, or runtime-only secrets.
- You need to separate local dev assumptions from production behavior.

## Do not use this skill when

- The task is only application logic with no release or deploy impact.
- The work is limited to tests or documentation.
- The change is purely infrastructure-specific and not represented in the app repository.

## Workflow

- Separate compile-time config from runtime config before editing any production settings.
- Keep secrets and environment-specific values in runtime configuration, not baked into source-controlled compile config.
- Make release startup, migration, and asset expectations explicit.
- Preserve the project’s existing deployment shape unless the task is intentionally changing it.
- Treat health and readiness behavior as part of deployability, not an afterthought.

## Checklist

- Secrets and host-specific values are not hardcoded.
- Runtime and compile-time config are not mixed accidentally.
- Release-time migrations use release-compatible commands.
- Asset build order still matches the project’s release path.
- Production logging and health behavior remain intentional.

## Validation

- Verify the changed config path in the closest available production-like environment or test.
- Confirm the app can read required runtime env vars and start with the updated settings.
- If migrations or assets changed, verify the release flow covers them in the expected order.
