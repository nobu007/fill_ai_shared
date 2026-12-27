# fill_ai_shared — Milestones and Work

Plan basis: 2026-12-22 / `0ee56a9f14da903966b017ce7cc315629025db74`.
Long-term direction: [docs/GOAL_LONG_TERM.md](docs/GOAL_LONG_TERM.md). Implementation and acceptance sources: `README.md`, `SHARED_MODULE_DESIGN.md`, `AUTOMATION.md`, and the existing tests.
Worker guidance: [docs/worker-instructions.md](docs/worker-instructions.md).

## Plan ID and Work ID

| Plan ID | Plan node | Work IDs |
| --- | --- | --- |
| `FAS-P1` | [Preserve the shared source interface](docs/GOAL_LONG_TERM.md#plan-and-purpose-mapping) | `FAS-W01` |

## Milestone

| ID | Outcome | Work | Completion gate |
| --- | --- | --- | --- |
| `FAS-M1` | Shared source changes remain compatible with the documented consumer boundary. | `FAS-W01` | The relevant shared export/API checks pass, and any consumer integration change is accepted in the owning app repository. |

## Work card

### Work FAS-W01

Status: ready
Task: Check shared exports and existing tests against the documented `@/shared/*` import and submodule boundary.
Acceptance: Record a concrete compatibility finding from the current exports and tests; any change remains backward-compatible, and required consumer integration evidence is left to its owning app repository.

#### Verify and preserve the shared import contract

#### Work details

- **Purpose**: keep common TypeScript/TSX source consumable by the existing app alias and submodule integration.
- **Plan Ref**: `FAS-P1`
- **Outcome**: a concrete compatibility finding for the requested shared change, with the existing API surface retained or an owner-coordinated migration defined.
- **Input and scope**: `src/`, package tests, `README.md`, `SHARED_MODULE_DESIGN.md`, and `AUTOMATION.md`; consumer repositories own pointer and app integration changes.
- **Work**: for a demand-backed shared change, identify affected exports and both-consumer placement; make only the required backward-compatible shared change and add/update focused tests.
- **Acceptance**: `npx vitest run` passes for affected shared behavior; shared imports used by the change remain available; any required consumer pointer/integration update is evidenced in its owning repository before a breaking interface is considered accepted.
- **Verification evidence**: focused Vitest output and source diff; consumer result or an explicit statement that no consumer-side change was required.
- **Dependency / start condition**: a concrete shared-code request or observed compatibility defect. Until then, this card is ready as the bounded next action to establish the evidence for the current interface without making speculative code changes.
- **Ownership**: this repo's shared source and tests only; app repositories own app integration and submodule pointer updates.
- **Wait / resume**: if app-side integration is required, keep that dependent portion waiting for the owning app's authorized update; preserve this repo's compatible source and resume from the resulting evidence.

## Completion and replanning

The work is complete only when its acceptance evidence is available. Reuse unchanged evidence and update only a changed plan node or dependent work. Do not start Dot or implement a work item as part of plan provisioning.
