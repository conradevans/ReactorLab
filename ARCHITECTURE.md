# ReactorLab Architecture

Status: verified workspace architecture through Phase 4D3.

[`REACTORLAB_CONTEXT.md`](REACTORLAB_CONTEXT.md) is the master narrative and
engineering handoff. This document is the focused architecture reference.
Repositories and Git history remain authoritative when newer.

## Current verified implementation

ReactorLab is currently a single-node personal developer cloud:

```text
                         ReactorLab
                  platform view and evidence
                    /          |          \
          MiniDeploy        MiniBase       host/recovery
        application runtime   data plane     evidence
                    \         /
                       MiniAI
              investigation and typed actions
                         |
             miniai-restart-canary
                bounded mutation fixture
```

| Component | Authoritative responsibility |
|---|---|
| ReactorLab | Unified platform state, historical observability, host recovery evidence, relationships, and the private MiniAI read contract |
| MiniDeploy | Source identity, builds, deployments, containers, health, logs, restart, redeploy, rollback, routing, and deployment history |
| MiniBase | PostgreSQL databases and roles, credentials, attachments, backups, restore, deletion safety, exploration, and Activity |
| MiniAI | Typed evidence, bounded reasoning, History, action policy, authorization, audit records, and narrow restart and rollback executors |
| miniai-restart-canary | Disposable application for restart proof without risking real workloads |

### Authoritative flows

MiniAI reads platform state through ReactorLab's loopback-only
`/internal/miniai/v1` contract. ReactorLab combines its own state with
validated MiniDeploy and MiniBase responses. Runtime and deployment logs remain
a deliberate exception read directly from MiniDeploy.

MiniAI sends `restart_application` through
`POST /deployments/{app}/restart` and uses MiniDeploy's private preconditioned
contract for `rollback_deployment`. MiniDeploy remains authoritative for
application lifecycle and container operations.

MiniDeploy and MiniBase use private authenticated integration contracts.
MiniBase owns the database and credential; MiniDeploy owns the application
binding and runtime injection. Code rollback and database rollback are separate
timelines.

### Current MiniAI actions

```text
awaiting_confirmation -> authorized -> executing -> succeeded
                    \              \-> failed
                     \-> cancelled
```

Assistant-suggested restart actions require confirmation. Rollback requires
explicit confirmation and warning acknowledgment. Confirm and Execute are
separate HTTP mutations. `restart_application` and `rollback_deployment` are
executable. Repository deployment is planned for Phase 5.

The restart executor persists `executing` before calling MiniDeploy. Rollback
commits a durable dispatch reservation first. Neither retries automatically
after dispatch. Definitive pre-mutation rejection can become `failed`.
Transport or response ambiguity leaves the action `executing`, records
`execution_outcome_unknown`, and projects durable `outcome_unknown` through
Execute, GET, History, and reload. An interrupted legacy execution without an
outcome event is also conservatively projected as unknown.

### Current persistence and deployment

- ReactorLab stores Activity and historical observability in SQLite.
- MiniDeploy stores deployment metadata, exact source identity, history, and logs.
- MiniBase stores non-secret metadata in SQLite and application data in a
  private PostgreSQL service with per-project databases and roles.
- MiniAI stores chats, History, proposals, and events in SQLite schema version 5.
  The Phase 4D3 migration preserved historical rows.
- Passwords and other secrets are not stored in ordinary metadata records.

The Dell is the production node. Services bind to loopback origins; public
traffic uses Cloudflare Tunnel and Cloudflare Access protects administrator
surfaces with origin-side validation. PostgreSQL has no public host port.

There is no current multi-node scheduler, consensus layer, or service mesh.

## Known current limitations

- Phase 4D1 durably records ambiguity and restores execution outcomes,
  categories, and timestamps through GET/History. Its automated, live
  assistant-suggestion, confirmation/execution, reload, and integrity acceptance
  passed; see `PRODUCTION_VERIFICATION.md`.
- MiniDeploy restart has no durable operation identity proving causation.
- Same-Dell backups do not protect against physical storage loss.
- Some Linux-specific code/tests do not run cleanly on the Mac; see
  [`TESTING.md`](TESTING.md).

## Future roadmap architecture

Phase 4D3 completed the action foundation. The [Roadmap V3 candidate](ROADMAP.md)
retains a single-node, self-hosted platform through the V1 release and schedules
secure multi-node operation after it. Phase 5 is **NOT STARTED**. Its
[orchestration prerequisite](ROADMAP.md#pre-phase-5-engineering-milestone)
is an isolated development tool, separate from MiniAI's runtime and typed
service contracts.

Future capabilities require explicit authorization and must not be described as
implemented.
