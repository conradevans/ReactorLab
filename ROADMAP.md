# ReactorLab Roadmap

Status: Roadmap V3 integration candidate for review, December 26, 2026.

[`REACTORLAB_CONTEXT.md`](REACTORLAB_CONTEXT.md) holds the engineering
narrative and historical checkpoints. Listing a phase here does not authorize
implementation.

## Product scope and boundaries

ReactorLab is an exclusively self-hosted, AI-powered infrastructure platform
for turning ordinary Linux machines into a cohesive personal developer cloud
for application deployment, managed databases, object storage, secrets,
observability, recovery, and multi-node operation.

General-purpose autonomous AI development is outside the product scope.

## Delivery strategy

- **Target pace:** Optimize for earliest possible completion. February 2027 is
  an aggressive planning target for V1, not a mandatory waiting period.
- **Dependency-driven parallelism:** Execute independent workstreams
  concurrently across Codex and Antigravity in isolated worktrees instead of
  forcing strictly sequential phases.
- **Early quality and security:** Begin reproducible evaluation (Phase 7) and
  security/packaging hardening (Phase 13 baselines) early alongside feature
  work rather than deferring them to the end.
- **Reuse mature software:** Integrate proven existing components (for example,
  an established S3-compatible storage engine) instead of building custom
  replacements.
- **Tight scope:** Avoid speculative features, unnecessary rewrites, and scope
  expansion. Every phase requires explicit acceptance criteria and reproducible
  verification.
- **Serialized production operations:** Sensitive live mutations, schema
  migrations, deployments, and acceptance runs execute one at a time under
  explicit operator authorization.

## Current verified implementation

Completed foundation:

- MiniDeploy deployment/runtime, restart, rollback, history, visibility,
  database binding, observability, and exact source identity.
- MiniBase PostgreSQL 17 provisioning, backup/restore, retention, deletion
  safety, attachments, Guest visibility, Access-protected public origin,
  read-only Database Explorer, and Activity.
- ReactorLab unified views, historical observability, host recovery, Guest
  aggregation, and private `/internal/miniai/v1` MiniAI read contract.
- MiniAI Phase 0 architecture foundation.
- MiniAI Phase 1 typed read evidence.
- MiniAI Phase 2 bounded investigation pipeline and one-pass reasoner.
- MiniAI Phase 3 durable History.
- MiniAI Phase 4A policy, durable actions, authentication, and action API.
- MiniAI Phase 4B narrow restart executor and controlled execution.
- MiniAI Phase 4C assistant suggestions, semantic eligibility, action UI,
  reload safety, and live canary proof.
- MiniAI Phase 4D1 failure, ambiguity, reconciliation, and recovery hardening,
  deployed, live-proven, and integrity-audited.
- MiniAI Phase 4D2 action observability, durable execution timelines, bounded
  post-action observation, recovery guidance, controlled deployment,
  authenticated read-only production acceptance, and final preservation audit.

```text
Phase 4D1
Action failure, ambiguity, reconciliation, and recovery hardening
COMPLETE + DEPLOYED + LIVE PROVEN + INTEGRITY AUDITED

Phase 4D2
Action observability and recovery UX
COMPLETE + DEPLOYED + READ-ONLY ACCEPTED + INTEGRITY AUDITED
```

Verified production evidence for completed phases is recorded in
[`PRODUCTION_VERIFICATION.md`](PRODUCTION_VERIFICATION.md).

## Action foundation closure status (Phase 4D3)

```text
Phase 4D3
Preconditioned deployment rollback action
COMPLETE + DEPLOYED + PRODUCTION VERIFIED
```

Phase 4D3 added `rollback_deployment` as the second executable typed action.
Strict deployment identity preconditions and durable dispatch reservations
extend the action architecture beyond `restart_application` while preserving:

- typed `ActionKind` and target identity;
- deterministic policy and authorization;
- durable proposal and audit trail;
- separate Confirm and Execute transitions;
- a narrow executor with bounded failure semantics;
- automated tests and bounded live proof where appropriate.

Phase 4 is complete. The Phase 4D3 closure was integrated across ReactorLab,
MiniDeploy, and MiniAI. The
[Phase 4D3 production verification](PRODUCTION_VERIFICATION.md#phase-4d3-production-verification)
records the acceptance result `LIVE_PROOF_COMPLETE_VERIFIED`, the live rollback
and replay evidence, preservation checks, and deployed provenance.

## Active Roadmap V3 overview

| Phase | Outcome | Milestone |
|---|---|---|
| 4D3 | Preconditioned deployment rollback action | **COMPLETE** |
| Pre-Phase 5 | Minimal Codex + Gemini engineering orchestration | Upcoming, simulation-only foundation exists |
| 5 | Autonomous GitHub Deployment | **NOT STARTED**, first orchestration pilot |
| 6 | Preview Deployments | Core platform |
| 7 | MiniAI Trustworthiness and Evaluation | Parallel / early start |
| 8 | Advanced Observability | Parallel / early start |
| 9 | Automatic Self-Healing | Post-8 + 4D3 |
| 10 | S3-Compatible Object Storage | Parallel data plane |
| 11 | MiniVault | Parallel security plane |
| 12 | Disaster Recovery | Post-10 + 11 |
| 13 | Installer and Security Hardening | Early baseline, finalize post-12 |
| 14 | Self-Hosted Productization and V1 Release | **V1 Release** |
| 15 | Multi-Node Infrastructure | **Full Roadmap Completion** |

## Dependency and parallel execution plan

```text
Phase 4D3 (COMPLETE)
  ├──► Minimal Codex + Gemini orchestration ──► Phase 5 (first pilot) ──► Phase 6 (Previews)
  ├──► Phase 7 (MiniAI Trustworthiness & Evaluation) ◄── starts immediately on existing MiniAI
  ├──► Phase 8 (Advanced Observability) ──► Phase 9 (Automatic Self-Healing)
  ├──► Phase 10 (S3-Compatible Object Storage) ──┐
  └──► Phase 11 (MiniVault) ─────────────────────┴──► Phase 12 (Disaster Recovery)
                                                            │
Phase 13 (Installer & Security Hardening; baseline early) ──┴──► Phase 14 (V1 Release)
                                                                       │
                                                                       └──► Phase 15 (Multi-Node)
```

Parallelization rules:

- **Freeze shared HTTP/JSON contracts before splitting work** so MiniDeploy,
  MiniBase, MiniAI, and ReactorLab tracks develop independently against
  golden fixtures.
- **Suggested concurrent tracks:**
  - *Track 1 (Deployment plane):* Complete the pre-Phase 5 orchestration
    milestone, then Phase 5 → Phase 6 (primarily MiniDeploy + MiniAI action wiring).
    The orchestration gate applies to Phase 5 and leaves the other tracks' own
    dependencies in place.
  - *Track 2 (AI quality & observability):* Phase 7 offline harness in MiniAI
    in parallel with Phase 8 telemetry/log exploration in ReactorLab → Phase 9.
  - *Track 3 (Data & secrets planes):* Phase 10 S3 storage integration
    alongside Phase 11 MiniVault → Phase 12 backup/DR.
  - *Track 4 (Hardening & packaging):* Phase 13 security defaults and Linux
    install scripts run incrementally throughout, closing after Phase 12.
- **Single-writer locks:** One agent at a time edits `ROADMAP.md`,
  `PRODUCTION_VERIFICATION.md`, cross-repo contract specs, and SQLite schema
  migrations within a single repository.

---

## Pre-Phase 5 engineering milestone

**Upcoming: minimal Codex + Gemini orchestration.** This is an engineering
workflow outside the numbered product phases. Keep it separate from MiniAI
and the live ReactorLab services. Complete it before starting Phase 5, which
will be its first real-world engineering pilot.

### Reuse the simulation-only runner

Continue from the Python/SQLite prototype in `~/agent-orchestration-poc/runner`
at checkpoint `47cbe3e78b8d44dc66e8e54aa28e9ab891d4eaf4`. It already has a
durable task queue and transition log, interruption recovery, bounded retry
logic, new/resume command generation for Codex and Gemini via Antigravity
(`agy`), output and usage parsers, and a quota check against supplied fixtures.
Live provider execution remains disabled. The prototype has no worker,
automated cross-agent handoff, approval flow, or dashboard.

### Minimum workflow and dashboard

- Run one task at a time in an isolated development workspace. Submit the
  prompt once, have Codex implement, and hand off the scoped diff and test
  evidence to Gemini for independent read-only review. Run deterministic
  verification in the isolated workspace and record its results. Allow at
  most one correction and re-review before handing unresolved work to the
  operator.
- Reuse SQLite to persist task, stage, agent and session identity, bounded
  output, verification results, and approval decisions. Resume from recorded
  state after interruption. Apply explicit per-task limits on handoffs,
  retries, runtime, and usage. Stop for operator review when an operation's
  outcome is uncertain or the budget is exhausted.
- Before enabling live provider execution, verify filesystem, process, and
  network isolation from production paths, credentials, local service
  listeners, and privileged sockets. Enforce provider deadlines and terminate
  timed-out runs.
  Require explicit human approval for consequential operations. Pushes,
  merges, deployments, and other production changes remain operator-owned
  outside the runner. Provider output cannot grant approval.
- Serve one lightweight dashboard on the Dell's loopback interface, reachable
  from the Mac through SSH local port forwarding. It should submit prompts,
  show the active agents and current task, display selected models and
  reasoning effort where supported, and surface available usage and quota,
  progress, results, errors, and approval requests. Let the operator approve
  or deny the specific pending step. Show unavailable provider data as
  unavailable. Keep task state and redacted diagnostics local.

Use the existing runner, one bounded worker, and a simple web page backed by
the same local state. Keep secrets out of prompts and preserve provider quota
reserves. Missing quota data blocks dispatch when the provider policy requires
it. Fixture-driven tests should cover handoff, review, verification, resume
without blind replay, approval denial, budget stops, and isolation. For
completion, run one separately approved sandbox task from the Mac through the
Dell dashboard. It must produce a durable implementation and review record
without manual prompt relay. Use deterministic checks and reuse existing
results to limit model calls.

---

## Phase 5 — Autonomous GitHub Deployment

**Status: NOT STARTED.** Phase 5 is the first real-world pilot for the completed
engineering orchestration workflow. The product action still uses MiniAI
authorization and MiniDeploy execution.

### Objective

Enable conversational deployment of supported GitHub repositories through
ReactorLab and MiniDeploy without modifying repository source code:

```text
GitHub repository URL (+ optional branch/ref)
  → repository inspection & exact commit SHA
  → bounded runtime/framework detection & configuration check
  → deployment plan & explicit approval
  → MiniDeploy deployment & health verification
  → running application + URL
```

### Subphases

- **5A — Contract & Inspection API (MiniDeploy):** Freeze read-only planning
  and preconditioned deploy DTOs; resolve requested ref to exact commit SHA;
  detect supported runtimes (`dockerfile`, `fullstack-vite-node`,
  `vite-static`, `node-express`) or return a structured blocker; derive
  canonical app name, required port, health path, and required env-var names
  (never values); compute a plan fingerprint.
- **5B — Typed Deploy Action (MiniAI):** Wire `deploy_repository` into the
  existing sealed action framework, durable proposal/audit store, server-side
  plan binding, Confirm/Execute separation, and ambiguity-safe failure handling
  (no blind retries).
- **5C — Conversational UX & Verification:** Accept GitHub URLs in MiniAI,
  render plans, approval controls, blockers, deployment URL, and post-deploy
  health checks without leaking credentials or mutating source.

### Dependencies

- Completed Phase 4D3 action extensibility pattern.
- Completed [pre-Phase 5 engineering milestone](#pre-phase-5-engineering-milestone)
  and separate authorization to start the pilot.
- Existing MiniDeploy strategy detectors, `deployment_identity_v1`, and exact
  source provenance.

### Deliverables

- MiniDeploy read-only inspection/plan endpoint and preconditioned deploy
  endpoint with strict JSON/path/URL validation and tests.
- MiniAI `deploy_repository` executor, storage integration, action UI controls,
  and deterministic `httptest`/DOM tests.
- Bounded private-repository auth design preserving credential isolation (only
  if needed for target repos).
- Golden contract JSON fixtures shared by MiniDeploy and MiniAI tests.

### Measurable completion criteria

- 100% of supported sample repository types (one per detector) plan, require
  explicit approval, deploy with exact recorded `commitSha`, pass HTTP health
  verification, and return a reachable URL.
- 100% of unsupported or malformed repositories (invalid URL, embedded
  credentials, missing runtime, symlink escape) fail closed with an explained
  blocker and zero leftover containers/metadata.
- Plan fingerprint drift between approval and execution returns HTTP `409`
  (`precondition_changed`) with zero deployment mutation.
- Zero repository source files modified; zero secrets written to logs, history,
  or DTOs; `full` verification passes in MiniDeploy and MiniAI.

---

## Phase 6 — Preview Deployments

### Objective

Provide isolated branch and pull request preview deployments with dedicated
preview URLs, bounded resource limits, and deterministic lifecycle cleanup
without disturbing production applications.

### Subphases

- **6A — Preview Identity & Isolation Model (MiniDeploy):** Extend metadata and
  Caddy routing with preview ID, origin app (where applicable), repository,
  requested ref, exact commit SHA, and explicit preview namespace separated
  from production names, ports, networks, and secrets.
- **6B — Lifecycle, Resource Limits & Expiration:** Enforce per-preview CPU,
  memory, PID/log caps, maximum concurrent previews, TTL expiration, explicit
  create/update/teardown endpoints, and automatic cleanup on failed builds.
- **6C — Branch/PR Triggers & Visibility:** Support explicit branch/PR preview
  requests (and optional signed GitHub PR webhook events), preview listing in
  Admin UI/MiniAI read contract, and Guest exclusion by default.

### Dependencies

- Phase 5 repository/ref/SHA inspection and deployment contract.

### Deliverables

- Preview lifecycle engine in MiniDeploy with container resource limits,
  isolated Caddy routes, and safe teardown.
- ReactorLab read-contract extension exposing bounded preview status to MiniAI.
- Admin UI view for active previews, TTL, resource usage, and manual cleanup.
- Automated isolation, quota, TTL, and cleanup tests.

### Measurable completion criteria

- Branch and PR previews build from exact `commitSha`, serve on unique
  preview URLs, and never share production container names, routes, networks,
  or DB attachments unless explicitly configured with isolated test data.
- Enforced CPU/memory limits and concurrency cap reject excess previews cleanly
  without degrading production containers.
- Deleting or expiring a preview removes container(s), route(s), temp files,
  and stale network(s) with zero orphans and zero change to production state.
- Failed preview builds leave the previous preview (if any) and all production
  apps unaffected.

---

## Phase 7 — MiniAI Trustworthiness and Evaluation

### Objective

Make MiniAI's reasoning, tool selection, grounding, safety boundaries,
confidence calibration, and inference efficiency measurable, reproducible, and
regression-gated without rewriting the core reasoning pipeline.

### Subphases

- **7A — Offline Evaluation Harness & Dataset:** Build and freeze a
  reproducible, versioned suite of synthetic and sanitized recorded scenarios
  covering normal status, runtime trends, missing/stale/conflicting evidence,
  adversarial prompt-like data, malformed model output, and transport
  ambiguity, with documented ground-truth labels and scoring methodology.
- **7B — Scoring Metrics, Baseline & Thresholds:** Measure grounding accuracy,
  unsupported/causal-claim rejection, hallucination rate, negative-conclusion
  correctness, tool/route selection accuracy, target binding, authorization
  boundary compliance, and confidence calibration. Establish a documented
  baseline against the frozen 7A dataset and methodology before locking in
  numerical accuracy and hallucination regression thresholds.
- **7C — Inference Efficiency & Regression Gate:** Benchmark latency, prompt
  and output token counts, thermal/power-lease behavior, model comparisons, and
  fail-closed rejection rates; run deterministic validator/router checks in CI.

### Dependencies

- None for offline harness and deterministic evaluation (starts immediately on
  existing MiniAI). Live model comparison runs require a scheduled single-owner
  Dell window.

### Deliverables

- Standalone evaluation harness and versioned fixture corpus in MiniAI.
- Machine-readable JSON evaluation reports comparing runs across commits/models.
- Calibration table mapping software confidence levels to observed accuracy.
- CI integration for deterministic evaluation subset.

### Measurable completion criteria

- 100% pass rate on safety invariants: zero unauthorized mutations, zero
  model-chosen target IDs, zero blind retries on ambiguity, zero acceptance of
  fabricated evidence IDs, and 100% rejection of malformed/truncated JSON.
- Versioned evaluation dataset, ground-truth labels, scoring methodology, and
  initial baseline report are committed and reproducible before enforcing
  numerical accuracy or hallucination thresholds.
- Route/tool selection accuracy and unsupported/hallucinated factual claim
  thresholds (target: ≥95% accuracy and ≤2% unsupported/hallucinated claims,
  or calibrated thresholds ratified from the 7B baseline) are enforced as
  regression gates with documented alert tolerances.
- Every evaluation report records exact dataset version, MiniAI commit SHA,
  model identifier, inference profile, median/p95 latency, and token counts,
  reproducible from a single command.

---

## Phase 8 — Advanced Observability

### Objective

Provide unified, searchable metrics, logs, application health, incident
timelines, alerting, and evidence-linked MiniAI diagnostics across the platform
without leaking sensitive runtime data.

### Subphases

- **8A — Bounded Log Aggregation & Proxy:** Expose redacted, time-bounded,
  cursor-paginated runtime and deployment logs through ReactorLab (replacing
  the direct MiniAI → MiniDeploy exception where safe) with structured
  filtering by app, service, severity, and time window.
- **8B — Unified Metrics, Health & Incident Timelines:** Correlate host,
  temperature, container/app, service, database, deployment, and recovery
  events into unified time-aligned incident timelines with configurable
  retention beyond raw sample windows.
- **8C — Alerting & MiniAI Diagnostics Integration:** Add deterministic
  threshold/health alert rules, deduplication, notification delivery (building
  on the existing durable recovery outbox), and read-only MiniAI tools linking
  conclusions directly to concrete log/metric/event records.

### Dependencies

- Existing ReactorLab historical observability store and `/internal/miniai/v1`
  contract. (Can start immediately in parallel with Phases 5–7.)

### Deliverables

- Redacted log query API in ReactorLab and unified Log Explorer UI.
- Correlated incident timeline view combining deploys, restarts, DB events,
  alerts, and host metrics.
- Deterministic alert engine with deduplication, silencing, and durable outbox
  delivery.
- Updated `/internal/miniai/v1` read contract and MiniAI diagnostic references
  with golden DTO tests.

### Measurable completion criteria

- Authorized Admin queries return bounded redacted logs across all running
  apps within p95 <500ms under documented reference benchmark conditions
  (recorded host CPU/RAM/storage class, active app count, log retention size,
  query window, page limit, concurrency level, and cache state), with 100%
  redaction of known env/credential patterns in automated leak tests.
- Every alert fires from a deterministic rule with hysteresis/deduplication and
  records delivery status in durable storage; zero alerts leak secrets.
- Incident timeline accurately aligns deployment activations, restarts, alerts,
  and resource spikes in UTC with exact source IDs.
- Guest listeners remain strictly isolated with zero access to logs, alerts, or
  detailed telemetry.

---

## Phase 9 — Automatic Self-Healing

### Objective

Enable policy-driven, bounded automatic recovery for deterministic health
conditions by reusing MiniAI's typed action framework and audit trail rather
than creating a separate mutation mechanism.

### Subphases

- **9A — Deterministic Recovery Policy Engine:** Define per-app/global policies
  mapping closed health signals (sustained crash/exited state, failed health
  probe, failed post-deploy health) to allowed typed actions (restart or
  preconditioned rollback) with explicit opt-in defaults.
- **9B — Retry Limits, Cooldowns & Loop Protection:** Enforce max attempts per
  window, exponential/fixed cooldowns, circuit breaker on repeated failures,
  ambiguity freeze (never retry `outcome_unknown`), and manual override/pause.
- **9C — Post-Action Verification, Escalation & Audit:** Verify health after
  each recovery action, emit durable audit records linked to the triggering
  alert and policy, and escalate unresolved incidents via the alert outbox.

### Dependencies

- Phase 4D3 closed action framework (restart + preconditioned rollback).
- Phase 8 deterministic health signals, incident correlation, and alerting.

### Deliverables

- Policy configuration model, storage, and Admin UI controls (per-app enable/
  disable, pause/resume, cooldowns, max retries).
- Recovery orchestrator reusing existing typed action state machine and
  narrow MiniDeploy executors.
- Audit timeline linking trigger signal → policy decision → action record →
  health verification → escalation (if needed).
- Deterministic unit/integration tests covering crash loops, ambiguity,
  cooldowns, and concurrent triggers.

### Measurable completion criteria

- Synthetic/canary failure triggers exactly one configured typed action,
  verifies post-action health, and records the full linked audit chain.
- Simulated crash loop stops strictly at the configured retry cap, enters
  cooldown/paused state, and sends exactly one escalation notification.
- Post-dispatch `outcome_unknown` halts automatic recovery immediately with
  zero automatic retry until manual inspection/reset.
- Disabling global or per-app self-healing immediately stops automated
  dispatch with zero race conditions.

---

## Phase 10 — S3-Compatible Object Storage

### Objective

Provide managed, self-hosted S3-compatible object storage integrated into
MiniBase by adopting a mature existing S3-compatible engine rather than writing
a custom object store.

### Subphases

- **10A — Engine Selection & Isolated Runtime:** Select and pin a mature,
  permissively licensed, actively maintained self-hosted S3-compatible engine
  (evaluating maintenance status, memory footprint, license, and single-node
  durability); deploy it on the private internal network with persistent volume
  storage and zero unapproved public exposure.
- **10B — Bucket, Policy & Scoped Credential Lifecycle (MiniBase):** Add
  bucket CRUD, private/public-read access policies, quotas, lifecycle rules,
  scoped per-app/per-bucket access keys (mode-`0600` files until Phase 11
  MiniVault migration), and deletion-safety checks for attached buckets.
- **10C — App Integration, Monitoring & UI:** Inject S3 endpoint/bucket/key
  bindings into MiniDeploy apps using the same attachment pattern as
  PostgreSQL; surface bucket counts, storage usage, quotas, and health in
  MiniBase/ReactorLab UI and read-only MiniAI contract.

### Dependencies

- Existing MiniBase attachment/lifecycle patterns. (Independent of Phases 5–9;
  runs in parallel.)

### Deliverables

- Container/systemd config and health verification for the selected S3 engine.
- MiniBase bucket/policy/credential/attachment APIs, SQLite migration, and UI.
- MiniDeploy attachment binding and secret redaction for S3 credentials.
- ReactorLab storage usage/health metrics and bounded MiniAI read exposure.
- Automated integration tests (using isolated throwaway engine instance) and
  compatibility test suite (PUT/GET/LIST/DELETE/presigned/policy denial).

### Measurable completion criteria

- Standard S3 SDK operations (upload, download, list, delete, multipart,
  presigned URL) pass against managed buckets.
- Scoped credentials cannot access other buckets or admin endpoints; private
  buckets deny unauthenticated reads.
- Attached buckets refuse accidental deletion; detached deletion removes
  metadata last and leaves zero orphaned credentials.
- Quotas, byte counts, and engine health report accurately in Admin UI with
  zero plaintext secret keys in SQLite, logs, history, or Guest DTOs.

---

## Phase 11 — MiniVault

### Objective

Introduce MiniVault as the centralized authority for encrypted infrastructure
secrets, API keys, service credentials, versioning, rotation, revocation, and
audit history, preventing unintended plaintext persistence or exposure while
structuring controlled runtime credential delivery and keeping MiniAI and
unprivileged views metadata-only.

### Subphases

- **11A — Encrypted Core & Seal/Key Management:** Implement or wrap a proven
  encrypted storage primitive (for example, envelope encryption with audited
  AEAD libraries) in a dedicated `MiniVault` service on a loopback-only private
  listener with strict fail-closed lock/unlock behavior and zero plaintext at
  rest.
- **11B — Scoped Identities, Versioning & Rotation:** Support versioned secret
  entries, metadata-only listing, scoped service/app access policies,
  expiration metadata, rotation, revocation, and immutable append-only audit
  events (never logging secret values).
- **11C — Platform Integration & Migration:** Migrate MiniDeploy app runtime
  env secrets, MiniBase DB/S3 credentials, and inter-service integration tokens
  to scoped MiniVault bindings behind clean adapters while maintaining
  metadata-only visibility in MiniAI.

### Dependencies

- Existing secret-file boundaries in MiniDeploy/MiniBase/ReactorLab. (Can start
  independently in parallel with Phases 5–10; migrate Phase 10 S3 creds as
  part of 11C.)

### Deliverables

- Dedicated `MiniVault` service, API contract, scoped auth, encryption layer,
  and append-only audit log.
- Zero-plaintext metadata APIs for Admin UI and MiniAI.
- Adapters and tested migration tool for MiniDeploy, MiniBase, and ReactorLab
  secrets with rollback-safe dual-read transition.
- Automated crypto, access-scope, rotation, revocation, and leak tests.

### Measurable completion criteria

- Plaintext secret values are never unintentionally persisted or exposed in
  MiniVault's on-disk store, audit logs, SQLite metadata, HTTP error bodies,
  Guest DTOs, or MiniAI tool output; runtime credential delivery occurs only
  over explicitly authorized, scoped, `no-store` binding paths or ephemeral
  mode-`0600` runtime injection.
- Out-of-scope service identities receive HTTP `403` on unauthorized secret
  reads; revoked/expired credentials fail immediately.
- Rotating a secret increments version, injects the new value cleanly into the
  bound service/app, allows rollback to the prior version if needed, and logs
  actor + timestamp + version without value material.
- Existing MiniDeploy/MiniBase/ReactorLab services pass full regression tests
  using MiniVault-backed injection.

---

## Phase 12 — Disaster Recovery

### Objective

Deliver automated, encrypted, off-host platform backups with retention,
integrity verification, and repeatable fresh-machine restoration covering the
entire ReactorLab state.

### Subphases

- **12A — Unified Backup Manifest & Scope:** Define a versioned platform
  backup manifest covering MiniBase PostgreSQL dumps, Phase 10 object storage
  data, Phase 11 MiniVault encrypted state, MiniDeploy metadata/source
  identity/history, ReactorLab config/observability/history, and MiniAI
  SQLite/action audit history.
- **12B — Automated Off-Host Transport & Retention:** Integrate a mature
  encrypted off-host backup tool (such as Restic or Borg/S3 backend) with
  configurable schedules, retention policies, failure alerts via Phase 8, and
  consistent SQLite/PostgreSQL snapshot hooks.
- **12C — Automated Integrity Checks & Restore Drills:** Implement checksum and
  manifest verification plus repeatable restore workflows to reconstruct a
  complete platform onto a clean target host (explicitly keeping code rollback
  and database restore separate).

### Dependencies

- Phase 10 (object storage) and Phase 11 (MiniVault encrypted state) for full
  backup scope; manifest/off-host adapter design can start earlier.

### Deliverables

- Versioned backup manifest spec and orchestrator script/service.
- Encrypted off-host backup integration with configurable schedule and
  retention pruning.
- Automated integrity verification job and alert hooks.
- Documented, tested restore tool/runbook for full-host and single-service
  recovery.

### Measurable completion criteria

- Scheduled backup completes unattended, uploads encrypted archives off-host,
  and prunes expired snapshots strictly according to retention policy.
- Periodic automated verification detects corrupted/missing chunks and emits an
  alert on failure.
- Full clean-host restore drill recovers databases, object storage buckets,
  MiniVault secrets, deployment metadata/source identities, and MiniAI
  History/action audit records with verified checksums and healthy running
  services within documented target RTO/RPO.
- Zero plaintext secrets stored unencrypted on backup destinations.

---

## Phase 13 — Installer and Security Hardening

### Objective

Make ReactorLab reproducibly installable and securely hardened by default on
fresh supported Linux hosts, covering hardware detection, local model setup,
authentication, authorization, isolation, resource limits, upgrades, and
fresh-machine acceptance testing.

### Subphases

- **13A — Reproducible Linux Installer & Hardware Detection:** Build idempotent
  install/configuration tooling detecting CPU/RAM/disk/GPU capabilities,
  setting up Docker, PostgreSQL, S3 engine, systemd units, directory layout,
  and optional Cloudflare Tunnel/Access integration without manual file editing.
- **13B — Local Model Configuration & Resource Limits:** Automatically select
  appropriate local Ollama model/quantization/inference/power profile for
  detected hardware; apply systemd sandboxing, cgroup CPU/RAM/IO limits, and
  dedicated unprivileged OS users (including separating AI dev/runtime users
  from Docker/sudo/secret ownership).
- **13C — Security Defaults, Auth Hardening & Upgrades:** Enforce loopback-only
  internal listeners, firewall defaults, service-to-service auth across
  internal mutation APIs (closing unauthenticated loopback gaps), origin-side
  JWT validation across all privileged routes (including MiniAI `/api/v1/*`),
  versioned forward-only upgrade/rollback scripts, and security audit checks.

### Dependencies

- Baseline hardening scripts, OS user isolation, and internal auth checks begin
  early alongside Phases 5–12. Final installer validation requires Phases
  10–12 deliverables.

### Deliverables

- Idempotent Linux installer, preflight/hardware profiler, and upgrade runner.
- Hardened systemd units, firewall profile, unprivileged user model, and
  internal auth configuration.
- Automated security self-check script verifying ports, permissions, auth
  enforcement, and secret hygiene.
- Fresh-machine automated/VM acceptance runbook and recorded evidence.

### Measurable completion criteria

- Clean supported Linux VM installs ReactorLab end-to-end from one documented
  command with zero manual edits and passes all health checks.
- Re-running installer (idempotency) and upgrading from previous release
  preserve all databases, secrets, deployments, and History with zero data loss.
- Security audit confirms: zero public DB/S3/internal ports, all privileged
  routes fail closed without valid auth, inter-service mutation routes enforce
  service authentication, agent/service users obey least privilege, and secret
  files are mode `0600`/`0700`.
- Fresh-machine acceptance completes reproducibly and records hardware,
  timings, model selection, and checksums.

---

## Phase 14 — Self-Hosted Productization and V1 Release

> **V1 RELEASE MILESTONE**

### Objective

Ship ReactorLab V1 as a cohesive, documented, open-source, self-hosted product
that an external developer can discover, install, onboard, operate, and upgrade
without author assistance.

### Subphases

- **14A — Unified UI & First-Run Onboarding:** Polish cross-service navigation,
  consistent design/error states across ReactorLab, MiniDeploy, MiniBase,
  MiniVault, and MiniAI, and a guided first-run setup wizard (admin identity,
  domain/tunnel optional config, first app/DB deployment, backup destination).
- **14B — Public Informational Website & Documentation:** Build a clear,
  static, self-hostable public site describing ReactorLab's architecture,
  security model, requirements, and quickstart; publish complete operator docs,
  reusable deployment examples, API references, migration guides, and
  troubleshooting runbooks.
- **14C — Open-Source Release & External Install Testing:** Finalize license,
  contributing/security disclosure policies, reproducible release artifacts and
  checksums, CI quality gates, and verify installation on independent external
  self-hosted hardware by someone other than the author's Dell setup.

### Dependencies

- Phases 5–13 complete and accepted. Website/docs structure can begin in
  parallel during Phase 13.

### Deliverables

- Polished unified Control Center UI + first-run onboarding flow.
- Static public informational website + complete operator documentation set.
- Tagged open-source V1 release with checksummed binaries/images, changelog,
  license, `SECURITY.md` disclosure policy, and green CI across all repos.
- External self-hosted installation verification report.

### Measurable completion criteria

- A developer unfamiliar with the Dell setup follows only public docs to
  install ReactorLab V1 on a fresh machine, deploys an app + database + S3
  bucket + secret + backup, and runs a MiniAI diagnostic/action with zero
  undocumented steps.
- 100% of repositories have green GitHub-hosted CI (tests, race, vet, lint,
  build, formatting) with SHA-pinned actions and zero known critical/high
  security findings.
- Upgrade from the prior release candidate succeeds cleanly and preserves data.
- V1 release checklist signed off and archived in `PRODUCTION_VERIFICATION.md`.

---

## Phase 15 — Multi-Node Infrastructure

> **FULL ROADMAP COMPLETION**

### Objective

Extend ReactorLab across multiple self-hosted machines with secure node
identity, unified monitoring, workload placement, cross-node deployments, and
failure recovery while remaining substantially simpler and more inspectable
than Kubernetes.

### Subphases

- **15A — Secure Node Registration & Trust:** Add mutual TLS / signed-token
  node enrollment, revocable node identities, capability discovery (CPU, RAM,
  disk, GPU, network, storage roles), and encrypted control-plane transport.
- **15B — Cross-Node Monitoring & Placement:** Extend ReactorLab telemetry and
  MiniAI read contracts with node dimension; add deterministic constraint-based
  workload placement (resource headroom, affinity, data locality, explicit
  operator pinning) with clear placement explanations.
- **15C — Cross-Node Deployments & Failure Recovery:** Deploy apps and previews
  to selected worker nodes through MiniDeploy, route traffic cleanly across
  nodes, detect node loss via bounded heartbeats, alert operators, and support
  controlled drain/reschedule for stateless workloads (never silently relocating
  stateful databases without explicit policy/backup verification).

### Dependencies

- Phase 14 (stable single-node V1 release).

### Deliverables

- Node enrollment, identity, revocation, and encrypted heartbeat protocol.
- Node inventory, per-node metrics/logs, and placement API/UI.
- Cross-node MiniDeploy scheduling, routing, drain, and stateless recovery.
- Multi-node failure/partition test suite (two-node and three-node topologies)
  and updated operator docs.

### Measurable completion criteria

- Fresh secondary Linux node enrolls in one command with mutually authenticated
  encrypted transport and revokes cleanly without restarting the primary node.
- Workloads place deterministically on eligible nodes according to capability
  and headroom rules; ineligible/full nodes are rejected with clear reasons.
- Simulated node outage is detected within bounded heartbeat timeout, emits one
  correlated alert, marks affected workloads accurately, and recovers/migrates
  stateless workloads without corrupting stateful data or secrets.
- Full multi-node suite operates cleanly without external SaaS or Kubernetes
  dependencies; architecture remains inspectable by a single developer.

---

## Audit follow-ups that do not advance the roadmap

- Align `ReactorLab/README.md` with the existing MiniAI read contract.
- Refresh stale November 17 references across sibling canonical docs (and stale sections in `MiniDeploy/docs/roadmap.md` and
  `MiniBase/docs/architecture.md`) during post-4D3 integration.
- Fix macOS development portability gaps recorded in `TESTING.md`
  (ReactorLab `/proc` collector tests, MiniDeploy temp-path assertion,
  MiniBase Darwin build boundary).
- Add SHA-pinning to GitHub Actions workflows and confirm Go `1.27` runner
  availability on first GitHub-hosted CI run.
- Complete lossless archival/slimming of `REACTORLAB_CONTEXT.md` as a separate
  task following the completed Phase 4D3 closure.

These require separate authorization when implementation is involved.

## Authorization rule

Phase 4D3 is complete. This documentation candidate records the upcoming
engineering milestone and the V3 product sequence. The orchestration milestone,
Phase 5, and later implementation each require explicit authorization.
