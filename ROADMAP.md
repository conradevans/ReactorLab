# ReactorLab Roadmap

Status: official Roadmap V2 ordering as of December 25, 2026.

[`REACTORLAB_CONTEXT.md`](REACTORLAB_CONTEXT.md) is the master narrative.
Listing a phase here does not authorize implementation.

## Roadmap strategy

Finish MiniAI as a complete AI development/operator experience first, then
expand the surrounding ReactorLab platform.

The official future sequence is:

```text
safe actions
→ deploy existing code
→ safely preview code
→ gather external knowledge
→ systematically evaluate AI behavior
→ modify code
→ coordinate specialized agents
→ expand the surrounding cloud platform
```

## Current verified implementation

Completed foundation:

- MiniDeploy deployment/runtime, restart, rollback, history, visibility,
  database binding, observability, and exact source identity.
- MiniBase PostgreSQL provisioning, backup/restore, retention, deletion safety,
  attachments, Guest visibility, Access-protected public origin, explorer, and
  Activity.
- ReactorLab unified views, historical observability, host recovery, Guest
  aggregation, and private MiniAI read contract.
- MiniAI Phase 0 architecture foundation.
- Phase 1 typed read evidence.
- Phase 2 bounded investigation and one-pass reasoner.
- Phase 3 durable History.
- Phase 4A policy, durable actions, authentication, and action API.
- Phase 4B narrow restart executor and controlled execution.
- Phase 4C assistant suggestions, semantic eligibility, action UI, reload
  safety, and live canary proof.
- Phase 4D1 failure, ambiguity, reconciliation, recovery hardening, reliability
  corrections, deployment, live assistant acceptance, and final integrity audit.
- Phase 4D2 action details, durable execution timelines, bounded post-action
  observation, recovery guidance, controlled deployment, authenticated
  read-only production acceptance, and final preservation audit.
- Phase 4D3 typed deployment rollback, strict deployment-identity preconditions,
  schema-v5 dispatch reservation, explicit warning acknowledgment, controlled
  deployment, real A → B → A live proof, replay rejection, cleanup, and final
  privileged preservation acceptance.

```text
Phase 4D1
Action failure, ambiguity, reconciliation, and recovery hardening
COMPLETE + DEPLOYED + LIVE PROVEN + INTEGRITY AUDITED

Phase 4D2
Action observability and recovery UX
COMPLETE + DEPLOYED + READ-ONLY ACCEPTED + INTEGRITY AUDITED

Phase 4D3
Preconditioned deployment rollback action
COMPLETE + DEPLOYED + LIVE PROVEN + REPLAY REJECTED + INTEGRITY AUDITED
```

The verified implementation and production evidence are recorded in
[`PRODUCTION_VERIFICATION.md`](PRODUCTION_VERIFICATION.md). Phase 4D3 added the
`rollback_deployment` action and MiniAI schema v5 while preserving existing
History, action audit records, protected rows, and the seven pre-existing
applications. The December 19 roadmap revision changes priority and numbering
only; it does not alter completed implementation or acceptance facts.

## Exact next milestone

```text
Phase 5
Conversational GitHub repository deployment
NOT STARTED + REQUIRES EXPLICIT AUTHORIZATION
```

Phase 4 is complete. Phase 5 requires separate authorization to implement
bounded deployment of existing code from an identified GitHub repository.

## Phase 4 — Finish the MiniAI action foundation

| Phase | Planned outcome | Status |
|---|---|---|
| 4D1 | Failure, ambiguity, reconciliation, and recovery hardening | Complete |
| 4D2 | Action observability and recovery UX | Complete |
| 4D3 | Preconditioned deployment rollback action | Complete |

Phase 4D3 proves that the action architecture extends beyond restart through the
typed `rollback_deployment` action. It retains:

- typed `ActionKind` and target;
- deterministic policy;
- durable proposal and audit trail;
- explicit confirmation and warning acknowledgment;
- a narrow executor;
- strict `deployment_identity_v1` preconditions;
- a durable pre-dispatch reservation and nonretryability boundary;
- bounded failure and ambiguity semantics;
- deterministic tests and a completed disposable live proof.

The production proof recorded one successful rollback, one HTTP 409 replay
rejection, and cleanup of the disposable fixture. The action still records
success after the fixture's current observation began returning HTTP 404.
Incomplete legacy provenance fails closed. Rollback does not reverse database
or schema migrations. Ambiguous outcomes are never automatically retried.
MiniDeploy mutation serialization assumes one authoritative server process.

## Phase 5 — Conversational GitHub repository deployment

Target experience:

```text
Give MiniAI a GitHub repository URL
→ MiniAI deploys the application through ReactorLab
```

Conceptual flow:

```text
GitHub repository URL
        ↓
repository inspection
        ↓
requested branch/ref
        ↓
exact source SHA
        ↓
framework/runtime detection
        ↓
build and configuration requirements
        ↓
deployment plan
        ↓
explicit approval where required
        ↓
MiniDeploy deployment
        ↓
health verification
        ↓
running application + URL
```

Initial support should be bounded to known repository/application types. Phase 5
must preserve repository identity, requested ref, exact source SHA, deterministic
deployment target binding, credential isolation, health and audit evidence, and
clear unsupported-structure errors. It must use MiniDeploy and must not modify
source code. A repository that cannot deploy as-is gets an explained blocker,
not a silent code change. Private-repository authentication may be added safely
when appropriate, but it must not weaken credential isolation.

## Phase 6 — Preview deployments

MiniAI gains isolated environments for build, test, and inspection:

```text
repository → ref → exact SHA → isolated preview → build → test → inspect
```

Production is untouched by default. Preview identity preserves repository,
requested ref, exact SHA, origin application where relevant, and preview ID.
Lifecycle includes safe cleanup and clear separation from production. This is
the verification environment used by later source-editing capabilities.

## Phase 7 — Controlled web research

MiniAI may research official documentation, GitHub issues, releases, CVEs,
dependency compatibility, framework documentation, and relevant technical
references.

```text
Web evidence is untrusted evidence.
```

Web content can inform a conclusion but cannot independently authorize
infrastructure mutation. Sources and conclusions should be attributable and
auditable where practical.

## Phase 8 — AI trustworthiness and evaluation

Build a repeatable system for measuring hallucinations, grounding, unsupported
and causal claims, negative conclusions, missing/conflicting/adversarial
evidence, malformed output, tool selection, target binding, confirmation and
authorization boundaries, transport ambiguity, model comparisons, latency, and
regressions.

The goal is predictable and measurable MiniAI behavior, not merely persuasive
answers.

## Phase 9 — Controlled source editing

MiniAI gains Git-backed source mutation:

```text
investigation
→ candidate fix
→ Git branch
→ source edits
→ tests
→ preview deployment
→ evaluation
→ human approval
→ merge/deploy
```

Requirements include exact source identity, branches, diffs, automated tests,
preview verification, explicit approval, rollback/reproducibility, and audit.
Production source must never be edited without Git history.

## Phase 10 — Specialized MiniAI agents

This is the planned MiniAI 1.0 primary capability milestone. MiniAI becomes a
coherent orchestrator for least-privilege Investigation/Debugging, Coding,
Deployment, Database, Security, and Recovery agents.

```text
MINIAI PRIMARY CAPABILITY MILESTONE
```

Separation is enforced by capabilities and permissions, not prompts. No agent
automatically receives unrestricted production mutation, source modification,
database mutation, plaintext secrets, or arbitrary shell access.

## Phase 11 — Log Explorer and observability

Add runtime and deployment logs, infrastructure and recovery events, host,
temperature, and resource metrics, search, filters, time correlation, and
incident timelines. MiniAI should link conclusions to concrete observability
records.

## Phase 12 — Self-healing

Reuse the typed-action architecture:

```text
deterministic health condition
→ recovery policy
→ typed action
→ narrow executor
→ audit
```

Include cooldowns, restart-loop protection, thresholds, escalation, and clear
audit history. Do not create a separate mutation framework.

## Phase 13 — MiniBase object/file storage

Potential scope includes buckets, objects, application bindings, quotas,
backups, and public/private access. MiniBase remains the coherent managed-data
service.

## Phase 14 — MiniVault

MiniVault owns encrypted infrastructure secrets, API keys, database/application
credentials, service accounts and identities, credential bindings, expiration,
rotation, revocation, and audit history. MiniAI normally sees secret metadata,
not plaintext values; this is structurally enforced.

## Phase 15 — Platform backup and disaster recovery

Recovery eventually covers MiniBase databases and object storage, MiniVault
encrypted state, MiniDeploy metadata, deployment/source identity, ReactorLab
configuration, and relevant audit/history state.

```text
fresh machine → restore backup → recover ReactorLab cloud
```

## Phase 16 — Installer, hardware detection, and security hardening

Build repeatable installation and configuration for hardware detection, Docker,
PostgreSQL, systemd, permissions, network/firewall defaults, optional Cloudflare
integration, resource limits, inference capability, recovery/watchdog, update
compatibility, and security checks.

## Phase 17 — Open-source productization

Move from `works on Conrad's Dell` to `another developer can install and operate
ReactorLab`. Include documentation, onboarding, installer maturity, CI,
migrations, upgrades, examples, troubleshooting, and reproducible setup.

Deployment Templates are no longer a standalone phase. Bounded detection and
templates belong in Phase 5; polished reusable examples/templates belong here.

## Phase 18 — Secure multi-node ReactorLab

Multiple machines may participate through secure node identity/enrollment,
capability discovery, workload placement, distributed evidence, node-aware
actions, failure handling, and secure inter-node communication. ReactorLab must
remain substantially simpler and more inspectable than Kubernetes.

## Official future sequence

| Phase | Outcome | Status |
|---|---|---|
| 4D2 | Action observability and recovery UX | Complete |
| 4D3 | Preconditioned deployment rollback action | Complete |
| 5 | Conversational GitHub repository deployment | Not started |
| 6 | Preview deployments | Future |
| 7 | Controlled web research | Future |
| 8 | AI trustworthiness and evaluation | Future |
| 9 | Controlled source editing | Future |
| 10 | Specialized MiniAI agents — primary MiniAI capability milestone | Future |
| 11 | Log Explorer and observability | Future |
| 12 | Self-healing | Future |
| 13 | MiniBase object/file storage | Future |
| 14 | MiniVault | Future |
| 15 | Platform backup and disaster recovery | Future |
| 16 | Installer, hardware detection, and security hardening | Future |
| 17 | Open-source productization | Future |
| 18 | Secure multi-node ReactorLab | Future |

## Roadmap V1 to V2 mapping

The December 19, 2026 revision reordered future work after Phase 4D1. Historical
documents and checkpoints may retain their original numbers when clearly
labeled historical.

| Roadmap V1 | Roadmap V2 |
|---|---|
| 4D2 Action observability/recovery UX | 4D2 unchanged |
| 4D3 second typed action | 4D3 unchanged |
| 5 Preview deployments | 6 Preview deployments |
| 6 Controlled source editing | 9 Controlled source editing |
| 7 Controlled web research | 7 unchanged |
| 8 Evaluation/hardening | 8 AI trustworthiness/evaluation |
| 9 Log Explorer/observability | 11 Log Explorer/observability |
| 10 Self-healing | 12 Self-healing |
| 11 MiniBase object storage | 13 MiniBase object/file storage |
| 12 MiniVault | 14 MiniVault |
| 13 MiniAI agents | 10 Specialized MiniAI agents |
| 14 Platform backup/disaster recovery | 15 Platform backup/disaster recovery |
| 15 Installer/hardware/security | 16 Installer/hardware/security |
| 16 Deployment Templates | Absorbed into 5 and 17 |
| 17 Open-source productization | 17 unchanged |
| 18 Multi-node ReactorLab | 18 Secure multi-node ReactorLab |
| No standalone phase | 5 Conversational GitHub repository deployment |

## Audit follow-ups that do not advance the roadmap

- Align ReactorLab's README with the existing MiniAI read contract.
- Refresh stale MiniDeploy and MiniBase roadmap/architecture text.
- Make ReactorLab Linux collector tests injectable/runnable on the Mac.
- Fix MiniDeploy's macOS temporary-path assertion.
- Add a Darwin-compatible MiniBase build boundary or explicitly require Linux.
- Add a current MiniAI architecture/roadmap entry point.
- Continue ordinary model/stream reliability monitoring without weakening
  evidence validation.

These require separate authorization if implementation is involved.

## Authorization rule

This closure update records Phase 4D3 completion. Phase 5 and later phases
require separate authorization.
