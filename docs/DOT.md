# Existing Driver Work Guidance

This file supplies work guidance to the repository's existing TAS dispatch path. It does not start a Dot process, add a scheduler, or change repository enablement or pause state.

## Target

- Plan: `FAS-P1` in [ORDER.md](../ORDER.md)
- Work: `FAS-W01` in [MILESTONES.md](../MILESTONES.md#work-fas-w01)
- Current action: [docs/GOAL.md](GOAL.md)

## Constraints

- Work only on `fill_ai_shared` shared source and its existing tests.
- Preserve the documented consumer boundary and backward compatibility.
- Consumer app integration and submodule pointer changes belong to the relevant app repository.
- Do not add a driver, daemon, schedule, release, deployment, or external notification path.
- Recheck the Work ID, acceptance evidence, and current repository state before execution; do not infer completion from this plan.
