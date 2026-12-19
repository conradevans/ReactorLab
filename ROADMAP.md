# ReactorLab Roadmap

Status: verified roadmap position as of December 19, 2026.

[`REACTORLAB_CONTEXT.md`](REACTORLAB_CONTEXT.md) is the master narrative.
Listing a phase here does not authorize implementation.

## Current verified implementation

Completed foundation:

- MiniDeploy deployment/runtime, restart, rollback, history, visibility,
  full-stack lifecycle, database binding, observability, and exact source identity.
- MiniBase PostgreSQL provisioning, backup/restore, retention, deletion safety,
  attachments, Guest visibility, Access-protected public origin, explorer, and Activity.
- ReactorLab unified views, historical observability, host recovery, Guest
  aggregation, and private MiniAI read contract.
- MiniAI Phase 0 architecture foundation.
- Phase 1 typed read evidence.
- Phase 2 bounded investigation and one-pass reasoner.
- Phase 3 durable History.
- Phase 4A policy, durable actions, auth, and action API.
- Phase 4B narrow restart executor and controlled execution.
- Phase 4C assistant suggestions, semantic eligibility, action UI, reload
  safety, and live canary proof.
- Phase 4D1 action failure, ambiguity, reconciliation, recovery hardening,
  reliability corrections, deployment, live assistant acceptance, and final
  integrity audit.

```text
Phase 4C2
Interactive confirmation/execution UI
COMPLETE + LIVE PROVEN
```

## Exact current milestone

```text
Phase 4D1
Action failure, ambiguity, reconciliation, and recovery hardening
COMPLETE + DEPLOYED + LIVE PROVEN
```

Primary repository: MiniAI. Dependencies: MiniDeploy restart and ReactorLab
current-state evidence. Fixture: miniai-restart-canary. MiniBase is outside the
milestone.

Acceptance intent:

- definitive pre-mutation rejection becomes a durable failed outcome;
- ambiguity remains explicitly unknown;
- reconciliation is GET-only and never retries mutation;
- current state is not mislabeled as causal proof;
- reload remains read-only;
- duplicate execution cannot duplicate restart;
- safe outcome, category, timing, and reconciliation facts are auditable;
- bounded canary proof validates unhappy paths.

The original `87cd296` hardening established durable outcomes and
GET/History/UI restoration with schema v4. Reliability commits `ad4d7c7`,
`fb122f4`, and `b560a99` then corrected evidence-reference diagnostics,
application/restart routing precedence, and empty-reference telemetry. Reviewed
commit `b560a994e0b04682d8206d99e7fd6636e07f3b3f` is deployed as Linux amd64
binary SHA-256
`2b03633028ce8bc45bad30ef2f367b818141a144993ee13af54f54b9786db1bc`.

Two read-only Qwen application-status regressions and the fresh assistant
restart flow passed. Live proof covers assistant proposal, Confirm without
execution, separate Execute, same-container restart, and read-only reload.
Earlier definitive-failure and duplicate-Execute proofs remain valid. The final
privileged audit passed schema v4 integrity, foreign keys, five historical
fixtures, and all preserved row hashes, with final totals of 32 History entries,
8 proposals, and 25 events. Production ambiguity was intentionally not induced.
No validator, authentication, authorization, or action safety boundary was
weakened. Full evidence is in
[`PRODUCTION_VERIFICATION.md`](PRODUCTION_VERIFICATION.md).

Phase 4D2, Action observability and recovery UX, is the exact next roadmap
milestone. It has not started and is not authorized by Phase 4D1 closure.

## Future roadmap

| Phase | Planned outcome | Status |
|---|---|---|
| 4D2 | Action observability and recovery UX | Future |
| 4D3 | Second narrow typed action | Future |
| 5 | Preview deployments | Future |
| 6 | Git-backed controlled source editing | Future |
| 7 | Controlled web research | Future |
| 8 | AI/action evaluation and hardening | Future |
| 9 | Log Explorer and observability | Future |
| 10 | Self-healing through typed actions | Future |
| 11 | MiniBase object/file storage | Future |
| 12 | MiniVault | Future |
| 13 | Least-privilege specialized agents | Future |
| 14 | Platform backup/disaster recovery | Future |
| 15 | Installer, hardware detection, security hardening | Future |
| 16 | Deployment templates | Future |
| 17 | Open-source productization | Future |
| 18 | Minimal secure multi-node ReactorLab | Future |

## Audit follow-ups that do not advance the roadmap

- Align ReactorLab's README with the existing MiniAI read contract.
- Refresh stale MiniDeploy and MiniBase roadmap/architecture text.
- Make ReactorLab Linux collector tests injectable/runnable on the Mac.
- Fix MiniDeploy's macOS temporary-path assertion.
- Add a Darwin-compatible MiniBase build boundary or explicitly require Linux.
- Add a current MiniAI architecture/roadmap entry point.
- Continue ordinary monitoring of model/stream reliability without weakening
  evidence validation; the Phase 4D1 acceptance regressions now pass.

These require separate authorization if implementation is involved.

## Authorization rule

The original documentation baseline was authorized only for audit/documentation.
The subsequent implementation task explicitly authorized:

```text
Phase 4D1
```

This authorization does not include Phase 4D2 or later. Phase 4D1 closure is a
hard stop; obtain new authorization before any later implementation.
