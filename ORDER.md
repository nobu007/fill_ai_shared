# fill_ai_shared — Short-term Plan

Long-term direction: [docs/GOAL_LONG_TERM.md](docs/GOAL_LONG_TERM.md).

## Current wave

Advance `FAS-P1`: keep the shared library's existing import and compatibility boundary explicit before future demand-driven changes. The current work is the initial readiness check for that stable interface; no app-specific implementation or consumer pointer update is in scope.

## Plan order

| Plan ID | Outcome | Work |
| --- | --- | --- |
| `FAS-P1` | Preserve the shared source interface and consumer ownership boundary. | [FAS-W01](docs/MILESTONES.md#work-fas-w01) |

## Constraints

- `fill_ai_shared` owns common source only; consumer integration and submodule pointer changes remain in their app repositories.
- Preserve backward compatibility, especially while `fill_ai` is paused and `proof_ai` remains active.
- No new driver, scheduled execution, release, or deployment is part of this plan.
