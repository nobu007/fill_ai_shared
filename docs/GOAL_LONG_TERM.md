# fill_ai_shared — Long-term Direction

Plan review: 2026-12-22. Basis: repository purpose and current source at `0ee56a9f14da903966b017ce7cc315629025db74`.

## Purpose and protected conditions

- Purpose: keep cross-app TypeScript/TSX code in a dedicated shared repository consumed through app submodules.
- Outcome: preserve the established `@/shared/*` import surface while providing code used by both `fill_ai` and `proof_ai`.
- Authority and constraints: `README.md` and `AUTOMATION.md` define the repository purpose and boundaries. Do not add app-specific code, package/release machinery, or scheduled drivers here.
- Ownership: this repository owns shared source; app repositories own their submodule pointers, runtime dependencies, integration, and app-level validation.

## Plan and purpose mapping

| Plan ID | Business reference | Repository purpose | Plan node |
| --- | --- | --- | --- |
| `FAS-P1` | `none` (no business reference supplied; use repository purpose) | `fill_ai_shared` | Preserve a stable, backward-compatible shared TypeScript interface for both consumers; see [MILESTONES.md#work-fas-w01](../MILESTONES.md#work-fas-w01). |

Reuse `FAS-P1` while this purpose and consumer boundary remain the same. Reassess only when the repository purpose, consumer set, or observed compatibility evidence changes. Do not record private business identifiers here.

## Current structure and evidence

| Responsibility | Source | Current observed state | Remaining condition |
| --- | --- | --- | --- |
| Shared source and import surface | `README.md`; repository-root `auth/`, `lib/`, `llm/`, `types/`, and `ui/` trees plus `config.ts` | Raw TypeScript/TSX is mounted by parent apps under their `src/shared` path and consumed through `@/shared/*`. | Consumer changes must retain compatible imports or coordinate pointer and integration changes in the consumer repo. |
| Shared versus app-specific placement | `SHARED_MODULE_DESIGN.md` | Only code shared by both apps belongs here. | Confirm both-consumer use before adding or relocating shared modules. |
| Development and delivery | `AUTOMATION.md` | Demand-driven development; app repos update submodule pointers after a push. | This repo does not trigger app deployments or pointer updates. |
| Validation | `AUTOMATION.md`, `package.json` | `npx vitest run` is the declared standalone test command. | Changes to shared behavior require relevant tests and consumer-side integration where available. |

## Stages

| Stage | User-facing outcome | Evidence | Dependency | Entry condition |
| --- | --- | --- | --- | --- |
| Stable shared interface | Both consumers can continue using common source through the established alias and submodule boundary. | Shared export/API tests and, for consumer integration changes, the consumer's own result. | Actual consumer demand and compatible pointer updates. | A concrete shared-code request identifies affected exports or behavior. |
| Controlled evolution | Shared changes remain useful to both apps without moving app-only behavior into this repository. | Placement rule, compatibility check, and consumer integration evidence. | Consumer-specific coordination remains owned by each app. | New shared capability is evidenced as needed by both consumers. |

The current wave and actionable work are defined in [MILESTONES.md](../MILESTONES.md). Reuse completed evidence; replan only changed nodes and dependent work.
