# ReactorLab API Contracts

Status: focused inventory verified November 17, 2026. This is not a generated
or exhaustive route reference. Source handlers and tests remain authoritative.

[`REACTORLAB_CONTEXT.md`](REACTORLAB_CONTEXT.md) is the master narrative.

## Current verified implementation

### ReactorLab to MiniAI

Private, GET-only namespace: `/internal/miniai/v1`.

```text
GET /overview
GET /observability/host
GET /observability/temperature
GET /observability/applications
GET /observability/applications/{id}
GET /observability/services
GET /observability/events
GET /deployments
GET /deployments/{app}
GET /deployments/{app}/history
GET /databases
GET /databases/{id}
GET /databases/{id}/backups
GET /activity
GET /recovery
```

The contract is bounded, typed, and unavailable from public/Guest listeners.
Partial availability is explicit. It excludes credentials, connection strings,
environment values, backup paths, raw logs, arbitrary files, SQL, and shell.
Runtime and build logs remain bounded direct MiniDeploy reads.

### MiniAI administrator actions

```text
POST /api/admin/actions
GET  /api/admin/actions?history_id={history-id}
GET  /api/admin/actions/{action-id}
GET  /api/admin/actions/{action-id}/events
POST /api/admin/actions/{action-id}/confirm
POST /api/admin/actions/{action-id}/cancel
POST /api/admin/actions/{action-id}/execute
```

Restart confirmation requires `{"confirm":true}`. Rollback also requires
`"acknowledge_warning":true`. Cancel and Execute require empty bodies. Confirm
records authorization without executing. Reload and reconciliation use GET
only. Execute requires a persisted, executable, authorized proposal and rejects
duplicates.

The deployed action implementation's Execute, action GET, and History action
GET share:

```text
execution_outcome = succeeded | failed | outcome_unknown
failure_category  = upstream_unavailable | upstream_rejected |
                    timeout | invalid_response | internal_error
```

Rollback additionally uses `precondition_changed` for a definitive
pre-mutation identity mismatch.

The API also exposes `execution_started_at`, `execution_completed_at`
(confirmed results only), and `outcome_recorded_at` when an outcome event exists.
An `executing` action without a terminal event projects as `outcome_unknown`,
including legacy interrupted dispatches. Explicit ambiguity is recorded by
`execution_outcome_unknown`; GET never appends events or retries execution.
Administrator responses use `Cache-Control: no-store`.

These semantics passed automated tests. Live definitive failure and direct-user
restart success persisted through GET; duplicate Execute requests returned 409.
A gateway returned HTML for the live 502 response, so the origin JSON body was
not verified through that intermediary. GET restored the durable failure;
an additional frontend test verifies HTML-error reconciliation without retry.
Fresh assistant-suggestion, separate Confirm/Execute, same-container restart,
and read-only reload acceptance subsequently passed.

### MiniAI to MiniDeploy restart

```text
POST /deployments/{app}/restart
```

Software binds the application ID. MiniDeploy checks existence and detached
database state before container restart.

- `200`: validated running response for the same application.
- `404`: definitive deployment-not-found rejection.
- `409`: definitive rejection such as a detached database.
- Other status, invalid/read-failed response, or post-dispatch transport
  failure: potentially ambiguous.

MiniAI does not redirect or automatically retry ambiguity.

### MiniAI to MiniDeploy rollback

The private rollback contract exposes `GET /internal/miniai/deployments/{app}/rollback-plan`
and `POST /internal/miniai/deployments/{app}/rollback`.
The plan binds the current and previous `deployment_identity_v1` fingerprints.
Execution revalidates both under MiniDeploy mutation serialization and returns
`409 precondition_changed` before mutation when either binding is stale.
MiniAI commits `execution_dispatch_reserved` before the POST and never
automatically retries a reserved or ambiguous rollback.

### MiniDeploy and MiniBase

MiniBase's loopback-only, bearer-authenticated integration includes:

```text
GET    /api/v1/integrations/minideploy/databases
POST   /api/v1/integrations/minideploy/databases
POST   /api/v1/integrations/minideploy/attachments
DELETE /api/v1/integrations/minideploy/attachments/{id}
GET    /api/v1/integrations/minideploy/attachments/{id}/binding
```

The binding route is the sole credential-bearing response and uses no-store
semantics. MiniDeploy separately exposes private deployment listing and
attach/detach lifecycle routes to MiniBase.

### Public and administrator boundaries

- MiniDeploy Guest: `GET /api/guest/deployments`.
- MiniBase Guest: `GET /api/v1/guest/status` and
  `GET /api/v1/guest/databases`.
- ReactorLab Guest aggregation: `GET /api/v1/guest/resources`.
- Administrator namespaces are distinct and Access-protected.
- Guest namespaces do not alias management routes.

## Phase 4D3 rollback contract

The second executable action, `rollback_deployment`, binds current and previous
deployment identities and commits the dispatch reservation before contacting
MiniDeploy. The
[Phase 4D3 verification record](PRODUCTION_VERIFICATION.md#rollback-contract-and-execution-boundary)
describes the preconditions and accepted execution boundary.

## Future roadmap contracts

The [Roadmap V3 candidate](ROADMAP.md) describes planned repository deployment,
preview lifecycle, MiniVault, and multi-node contracts. Future contracts must
preserve bounded typed input, least privilege, explicit authorization, durable
audit, and ambiguity-safe execution.
