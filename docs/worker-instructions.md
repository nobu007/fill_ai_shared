# fill_ai_shared Dedicated Worker Instructions

## Mission

Work only on `FAS-W01` from [MILESTONES.md](../MILESTONES.md#fas-w01), under plan `FAS-P1` in [ORDER.md](../ORDER.md). The canonical repository direction is [docs/GOAL_LONG_TERM.md](GOAL_LONG_TERM.md).

## Fixed boundaries

- Keep code shared by both `fill_ai` and `proof_ai` in this repository; app-specific code stays in its app repository.
- Preserve the existing `@/shared/*` surface and backward compatibility. Check consumer-side acceptance before treating a breaking change as complete.
- Follow [AUTOMATION.md](../AUTOMATION.md) for demand-driven work, tests, and downstream submodule ownership.
- Do not add a new driver, schedule, release, deployment, or notification route.

## Acceptance

For a concrete shared change, retain or update focused shared tests and run the relevant `npx vitest run` checks. Record direct test output and the source change. Consumer integration and pointer changes are accepted only by their owning app repository; do not claim those results without evidence.
