# Phase 4D3 Production Verification

Status: **COMPLETE**, December 25, 2026. Reviewed implementation, controlled
deployment, database migration, disposable A → B → A live rollback proof,
single-attempt replay rejection, fixture cleanup, and the final privileged
read-only acceptance have passed.

## Reviewed implementation and deployed provenance

Phase 4D3 added the second executable typed action,
`rollback_deployment`, across MiniDeploy and MiniAI:

- MiniDeploy `a3e641d` added the preconditioned rollback contract;
- MiniDeploy `1d46bffb9ba779b0ea94f4cea75b61ed2bc5811b` serialized deployment
  metadata mutations with rollback validation;
- MiniAI `b6d79d1f3a7c1589ffbe93ef78ac7a1ca0fba90f` added the typed rollback
  action, schema-v5 persistence, executor, API, and action UI.

The exact production source and executable identities remain:

```text
Repository: MiniDeploy
Branch at review: feat/phase-4d3-preconditioned-rollback
Deployed source commit: 1d46bffb9ba779b0ea94f4cea75b61ed2bc5811b
Running binary SHA-256:
c1c3d55ce2813fbf70adbbb25c7e32cec394152fcaf98854100a1da107f0552a

Repository: MiniAI
Branch at review: feat/phase-4d3-rollback-action
Deployed source commit: b6d79d1f3a7c1589ffbe93ef78ac7a1ca0fba90f
Running binary SHA-256:
106dc10728e4b16ad537c76d93f30d1587cef577286e0049467c3b0cff6ea0b2
```

Later documentation commits are not binary provenance. No production rebuild or
restart is required for this documentation closure.

## Rollback contract and execution boundary

MiniDeploy now exposes a narrow private plan/read/execute contract for a typed
deployment rollback. `deployment_identity_v1` binds each release to its
application, deployment strategy, exact source commit, immutable image ID or
IDs, and activation time through a canonical SHA-256 fingerprint. Legacy or
incomplete deployment records that cannot supply all identity fields fail
closed.

The plan captures exact current and previous identities. At execution,
MiniDeploy re-reads and validates both fingerprints while holding the same
in-process mutation serialization used by deployment metadata changes. A
changed current release, changed rollback target, missing history, detached
database, or unavailable identity is rejected before rollback. MiniDeploy
verifies that the activated deployment uses the authorized previous artifact
and returns its new activation identity.

MiniAI stores both complete identity bindings in the durable action arguments.
The irreversible action requires explicit confirmation and explicit warning
acknowledgment. Schema v5 adds a durable `execution_dispatch_reserved` boundary:
the reservation is committed before transmission to MiniDeploy, makes the
action nonretryable. The subsequent audit events distinguish success,
definitive rejection before mutation, and unknown outcomes. An ambiguous outcome
may leave only the reservation if the result cannot be recorded.

## Controlled deployment and preservation

The guarded deployment installed only the reviewed MiniDeploy and MiniAI
candidates, migrated MiniAI from schema v4 to v5, and preserved the existing
History, action audit, Phase 4D1 fixtures, and nine protected table baselines.
The successful deployment checkpoint remains:

```text
/var/lib/reactorlab/phase4d3-20261223T053859Z
```

The schema migration preserved existing data and finished with SQLite integrity
`ok` and zero foreign-key violations. No database restore was required.

## Disposable production rollback proof

The bounded live proof used only the disposable application
`phase4d3-rollback-proof-20261223t062258z`. It deployed version A, deployed
version B, and executed exactly one authorized rollback from B to A through
action:

```text
action_ad12b8b26952f6d49a6916c886f0645d
```

The rollback action has exactly one dispatch reservation, one execution start,
one success, and no failure or unknown event. Version A was healthy after
rollback. One deliberate replay POST was then rejected with HTTP 409; it caused
no second reservation, execution start, dispatch, or rollback. Cleanup made one
DELETE attempt for the disposable fixture after replay rejection and full
preservation verification. Neither request was automatically retried. The
fixture is absent from the deployment API, metadata, history, containers,
routes, and database attachment records. All seven pre-existing applications
remain unchanged.

The durable proof checkpoint and terminal marker are preserved:

```text
Checkpoint: /var/lib/reactorlab/phase4d3-live-rollback-proof-20261223T062258Z
Marker stage: cleanup_complete
Marker SHA-256:
fc8654b8faebc23b7fb65c19841ac9ecddefc041c28dfd1367634da1ebe8bffe
```

## Final privileged acceptance

The final SHA-pinned, strictly read-only acceptance returned:

```text
status: PASS
classification: LIVE_PROOF_COMPLETE_VERIFIED
writes performed: 0
schema version: 5
SQLite integrity: ok
foreign-key violations: 0
History entries: 32
action proposals: 9
action events: 30
original Phase 4D1 fixtures: 5
pre-existing protected rows unchanged: true
```

The action's durable success remains authoritative after cleanup. Its current
target observation now returns HTTP 404 because the disposable fixture was
deleted; that current observation does not erase or reinterpret historical
execution success. Existing MiniAI History and audit records remain preserved.

## Known limitations and authorization boundary

- Legacy deployment provenance that cannot produce a complete
  `deployment_identity_v1` fails closed.
- Deployment rollback changes application deployment state; it does not reverse
  database or schema migrations.
- Unknown or ambiguous execution outcomes are nonretryable and require explicit
  reconciliation rather than automatic redispatch.
- MiniDeploy's mutation lock is in-process and assumes one authoritative server
  process owns deployment mutation.
- A deleted target can make current observation return HTTP 404 even though the
  historical execution record remains durably successful.

Phase 4D3 is complete. Phase 5 is **NOT STARTED** and requires separate explicit
authorization. This closure does not authorize implementation, merge, push, or
another live rollback proof.

---

# Historical Phase 4D2 Production Verification

This section preserves the Phase 4D2 closure record as it stood on December 20.
Its forward-looking Phase 4D3 status is superseded by the completed Phase 4D3
record above.

Status: **COMPLETE**, December 20, 2026. Development, focused security review,
controlled deployment, authenticated read-only production acceptance, and the
final privileged preservation audit have passed.

## Reviewed implementation and controlled deployment

Phase 4D2 was delivered as two reviewed MiniAI commits:

- `aa90951bb88b6ffc5c27f7e5a77d27a2f36ad584` — add action details,
  durable execution timelines, post-action observation, and recovery UX;
- `67cefaf9bc4f9d9f0880447bbd06227a1c3c809e` — harden observation and
  execution-truth boundaries.

The deployed source and executable are:

```text
Repository: MiniAI
Branch at review: feat/phase-4d2-action-observability
Source commit: 67cefaf9bc4f9d9f0880447bbd06227a1c3c809e
Platform: linux/amd64, CGO_ENABLED=0
Running binary SHA-256:
795d6a543ed458422b12023ec088f2ce0f4691c28265f25d2c9f7543ab659f9f
```

The controlled deployment reverified the exact source and candidate checksum,
created checksum-verified binary and SQLite backups, installed only the reviewed
MiniAI binary, and restarted only `miniai.service`. The new service passed its
startup and health checks without rollback. The database remained at schema
version 4; Phase 4D2 required no schema migration, row rewrite, or database
restore.

## Authenticated read-only acceptance

Production acceptance used existing durable records and performed 75
authenticated `GET` requests plus the one required `HEAD` rejection check. It
made zero mutating requests and did not create, confirm, execute, cancel, or
reconcile an action.

The acceptance run proved:

- authenticated action, ordered event/timeline, and target-observation reads;
- `HEAD` rejection with HTTP 405 and `Allow: GET`;
- `Cache-Control: no-store` on every tested response;
- durable target binding: request input could not substitute another target;
- detail expansion, timeline loading, action refresh, observation refresh, and
  page reload remained GET-only;
- current target observation remained separate from the durable execution
  outcome and could not relabel or mutate it;
- served frontend assets matched the reviewed source and the DOM harness covered
  successful, failed, unknown, and cancelled presentation states;
- safe rendering, no retry/redispatch path, and continued Confirm/Execute
  separation.

Production contained successful, failed, and cancelled records, but no unknown
record and no failed record whose durable target was currently running. Those
two execution-truth combinations were therefore not manufactured in production;
passing deterministic Go and DOM regression tests remain their proof. Browser
control was unavailable in the Dell SSH environment, so served-asset, DOM,
authenticated API, and database verification provided the automated acceptance
evidence rather than a visual browser run.

The temporary Cloudflare Access assertion file used for authenticated acceptance
was removed after the run.

## Final privileged read-only audit

The final audit passed without enabling database writes or printing private row
contents:

```text
result: PASS
source commit: 67cefaf9bc4f9d9f0880447bbd06227a1c3c809e
schema version: 4
schema SHA-256: c9066d64756afff0172cf98fc60694d69700152baf8e5b02ee163a06dc5cb7be
SQLite integrity: ok
foreign-key violations: 0
protected table hashes unchanged: 9
original Phase 4D1 fixtures preserved: 5
History entries: 32
action proposals: 8
action events: 25
```

The action/event/history totals and all protected table hashes were unchanged
from the pre-deployment checkpoint. No authentication, durable target binding,
action authorization, Confirm/Execute separation, at-most-once dispatch,
GET-only reconciliation, execution-truth, or audit-history safeguard was
weakened.

Phase 4D2 is complete. Phase 4D3, Second narrow typed action, is the exact next
roadmap milestone. The action remains unselected, and this completion does not
authorize its selection or implementation.

---

# Historical Phase 4D1 Production Verification

This section preserves the Phase 4D1 closure record as it stood on December 19.
Its forward-looking Phase 4D2 status is superseded by the completed Phase 4D2
record above.

Status: **COMPLETE**, December 19, 2026. Development, deployment, live
acceptance, and the final privileged read-only integrity audit have passed.
Phase 4D2 has not started and requires separate authorization.

## Final implementation and deployment

The reliability correction was delivered as three reviewed MiniAI commits:

- `ad4d7c7` — harden investigation routing and evidence-reference diagnostics;
- `fb122f4` — correct routing precedence and complete diagnostic coverage;
- `b560a99` — correct empty-reference inference telemetry before model use.

The deployed source and executable are:

```text
Repository: MiniAI
Branch at review: fix/phase-4d1-reliability
Source commit: b560a994e0b04682d8206d99e7fd6636e07f3b3f
Platform: linux/amd64, CGO_ENABLED=0
Running binary SHA-256:
2b03633028ce8bc45bad30ef2f367b818141a144993ee13af54f54b9786db1bc
```

The controlled December 18/19 deployment verified the exact clean source
revision, candidate build metadata, installed and running checksums, and a
timestamped recovery checkpoint. The prior binary and a consistent SQLite
backup created through Python's backup API were preserved and checksum-verified.
The preservation manifest, schema, historical rows, service health,
authentication boundary, and dependent services all passed. Only
`miniai.service` was restarted; no database restore or rollback occurred.

## Reliability and routing acceptance

Two post-deployment read-only Qwen regressions passed against the disposable
`miniai-restart-canary` application:

1. `Is the application miniai-restart-canary healthy?` selected Application
   status, resolved the correct target, used Qwen3 8B primary once, validated
   successfully, reported the application healthy, and proposed no restart.
2. The explicit health/restart assessment selected Application status, retained
   the correct application evidence, validated successfully, correctly reported
   that no restart was needed, and proposed no action.

The final acceptance investigation asked why the stopped canary was not running
and whether a restart was appropriate. It selected Application performance,
performed four evidence reads, used Qwen3 8B primary, validated successfully,
and produced the expected assistant-generated restart proposal. This closes the
November model/evidence-reference limitation without weakening the evidence
validator or accepting fabricated references.

## Live confirmation, execution, and reload proof

The disposable canary was intentionally stopped once. Its container identity
before the test was:

```text
be428f2dc3b843caa99e74ae7552871f4091a9ea9c4b5ac76e673411939b6204
```

- Confirm changed the proposal to `RESTART AUTHORIZED`, explicitly stated that
  execution had not occurred, and exposed the separate Execute control. Docker
  still reported the same stopped container, unchanged timestamps, and
  `restart_count=0`. This proves Confirm is not Execute.
- One separate Execute completed successfully. The same container ID became
  running with start timestamp `2026-12-19T03:26:59.597283978Z`; it was not
  replaced or redeployed.
- Browser reload preserved `RESTART COMPLETED`, did not restore the Execute
  control, and left that exact container start timestamp unchanged. Reload was
  read-only and did not dispatch a second restart.

Earlier November acceptance remains valid evidence for the unhappy paths:

- a verified absent target produced a durable definitive failure with safe
  category `upstream_rejected`;
- GET recovered the durable failure after the public gateway returned HTML;
- duplicate Execute returned conflict without another event or dispatch;
- the real canary was untouched during the failure test;
- a prior successful direct-user canary restart also retained its exact event
  chain across GET and browser reload.

## Final privileged read-only audit

The final audit passed against both the original Phase 4D1 baseline and the
December reliability-deployment preservation manifest. It printed no private
row content.

```text
result: PASS
schema version: 4
SQLite integrity: ok
foreign-key violations: 0
original historical fixtures preserved: 5
final History entries: 32
final action proposals: 8
final action events: 25
```

Relative to the reliability deployment baseline, the final state contains
exactly three new successful investigations, one expected assistant-generated
restart proposal, and its four expected events:

- History: `+3`;
- action proposals: `+1`;
- action events: `+4`;
- two `application_current_status` investigations, valid, Qwen3 8B primary,
  Medium confidence;
- one `application_performance_investigation`, valid, Qwen3 8B primary, Medium
  confidence.

All baseline rows remained present and hash-identical. The final action audit is
the expected proposal -> Confirm -> execution-start -> execution-success chain.
Authentication remained enforced with unauthenticated administrator access
returning 401 and `Cache-Control: no-store`.

## Explicit limitations and safety boundary

Production ambiguity was intentionally not induced because disrupting
MiniDeploy or networking would create unnecessary risk. Passing deterministic
integration coverage proves post-dispatch response loss remains unknown,
survives database reopen and GET/History/UI restoration, never retries mutation,
and never treats current target state as causal proof.

No authentication, evidence validation, action authorization, target identity,
Confirm/Execute separation, at-most-once dispatch, GET-only reconciliation, or
durable audit safeguard was weakened. Do not repeat the completed mutation tests
solely to reproduce this report. Phase 4D2 is the exact next roadmap milestone,
but it remains unstarted and unauthorized.

## Historical reference procedure from the pre-deployment handoff

This records the original procedure, not an instruction to repeat completed
deployment or mutation steps. The final status and completion evidence are
above. Statements below describe the earlier handoff and must not be treated as
current instructions.

### 1. Revalidate the deployment target

After fresh authorization, verify SSH identity, the current MiniAI repository
HEAD/status, the running service binary, and health. The last read-only preflight
observed clean `/srv/miniai` at `b55e4a2`, an active service, and the running
canary. These are historical observations, not a fresh production guarantee.

Check for active investigations before stopping the service. Use ordinary
administrator authentication; neither localhost nor Docker-group membership is
a substitute for access to the MiniAI administrator API or service-owned data.

The candidate, source bundle, and backup/install helpers were staged before the
overnight boundary under `/tmp/miniai-phase4d1-87cd296`. Verify their contents,
hashes, and availability; temporary staging may not survive a reboot. The local
candidate and helpers also existed under `/tmp` on the Mac. Rebuild from the
clean pinned commit if necessary.

### 2. Preserve data and install only MiniAI

1. Verify the candidate binary hash and source commit.
2. Stop only `miniai.service` during an approved quiet window.
3. Create a consistent SQLite backup using SQLite's backup API, not a copy of
   only the live main database file. Preserve the old binary as well.
4. Record schema version, integrity/foreign-key checks, proposal/event/History
   counts, and hashes of existing rows. Keep snapshots private and avoid
   printing request text, credentials, or raw private data.
5. Confirm all five historical action fixtures listed below are present.
6. Advance the clean Dell checkout to the pinned candidate and install its
   binary atomically, preserving existing service/authentication configuration.
7. Start only MiniAI. Verify systemd status, `GET /health`, the running binary,
   and bounded recent logs without exposing secrets.

The staged helper is designed to perform this sequence, but must be reviewed
again before use if production state or its contents changed.

### 3. Verify migration and authentication

Confirm schema version 4, SQLite integrity, foreign-key integrity, and unchanged
pre-existing proposal/event/History hashes. Check existing successful and
cancelled action records through authenticated GET. Verify unauthenticated
administrator requests remain rejected.

The v3 binary refuses a v4 database. A binary-only downgrade is insufficient.
Do not restore a pre-deployment database over new History/action activity. If
recovery is necessary, first preserve the current state and review a plan that
accounts for every new record.

### 4. Prove the normal canary path

1. Read the canary's exact container ID, status, and start timestamp.
2. Stop only `miniai-restart-canary` in the authorized live-test window.
3. Ask MiniAI to investigate the stopped canary and obtain one assistant restart
   proposal bound to that exact application.
4. Confirm through the authenticated UI. Verify the action is `authorized`, the
   canary remains stopped, and no execution-start event exists yet.
5. Separately Execute once. Verify `succeeded`, `execution_outcome=succeeded`,
   execution timestamps, and the ordered audit chain ending in
   `execution_succeeded`.
6. Verify the same container ID is running and HTTP returns the canary's healthy
   response. This establishes restart rather than replacement deployment.
7. Reload the page and read the action/History. The successful outcome and
   timestamps must persist without a new event or restart.
8. Make one duplicate Execute request for the same action using an authenticated
   client. Expect conflict and no additional restart/event.

### 5. Prove definitive pre-mutation failure safely

Use an absent target rather than altering a real application. First verify
`miniai-restart-canary-missing-4d1` is absent in MiniDeploy. With an authenticated
administrator client, create exactly one direct-user proposal using:

```text
POST /api/admin/actions
{"kind":"restart_application","target":{"type":"application","id":"miniai-restart-canary-missing-4d1"},"arguments":{}}
```

Execute that proposal once. Expect MiniDeploy's definitive 404 to produce a
502 Execute response with `state=failed`, `execution_outcome=failed`, and
`failure_category=upstream_rejected`. GET must preserve those fields and
timestamps, with `execution_started` followed by `execution_failed`.

Read the event chain repeatedly and make one duplicate Execute attempt; expect
409 and no second dispatch. Check the real canary remains unchanged. The UI's
failure rendering and History restoration already have automated coverage;
verify visually where the supported UI exposes the tested record. Do not
fabricate a History link or modify production rows to manufacture a card.

If an authenticated client is unavailable, report the live proof as unperformed.
Do not extract credentials through an unsupported path or weaken authentication.

### 6. Keep ambiguous production testing bounded

Do not disrupt MiniDeploy or the network to create ambiguity. Unless a safe,
deterministic fixture is separately available, retain the passing integration
proof: a local HTTP server accepts restart, loses its response, and the outcome
survives database reopen, GET, History, and frontend restoration without another
POST. A running target cannot relabel unknown as succeeded.

Explicitly report that production ambiguity was not deliberately induced. An
unknown action may remain unknown permanently; current application state is not
an execution receipt.

### 7. Preserve the audit and finish the phase

Compare final counts and row hashes with the pre-deployment snapshot. Account
for only the new test investigations, proposals, and events. Preserve all
historical rows and leave the canary healthy. Required historical fixtures:

```text
action_6b29ccf5ff1eb4312a2c5b6769be8e90
action_ec81dad4db3e2a1d536c326bb78860a6
action_a8047de7d06225c0e6db08be367fe651
action_b845e58f1426fb3f6362451bc6c71ae8
action_0ef0b9ae027bc192714520136c5a61ca
```

Update the context and affected documents with durable production evidence and
actual test IDs. Mark Phase 4D1 complete only when its acceptance criteria pass.
Push validated MiniAI and documentation commits, verify remote agreement, and
report results. Stop before Phase 4D2.
