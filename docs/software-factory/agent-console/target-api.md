# Target API

## 1. Principles

The target API expresses the Software Factory domain without imposing REST, GraphQL, RPC, broker or streaming protocol. The examples use HTTP notation to make responsibilities concrete.

Mandatory principles:

- separation of commands/queries/events;
- opaque identifiers for internal resources;
- preservation of SDD and GitLab business references;
- asynchronous and idempotent sensitive commands;
- server-side authorization check for each action;
- optimistic concurrency for mutable resources;
- stable pagination and bounded filtering;
- structured and correlatable errors;
- explicit versioning;
- no sensitive data in URLs, logs or events.

## 2. Main resources

| Resource | Description |
|---|---|
| `/projects` | Access boundary and logical configuration |
| `/repositories` | Accessible repositories and revisions |
| `/lots`, `/features` | SDD Projections |
| `/work-packages` | Approved work units |
| `/contracts` | Immutable execution contracts and versions |
| `/authorizations` | Limited and revocable mandates |
| `/runs` | Business Execution Requests |
| `/attempts` | Concrete attempts |
| `/claims` | Scheduling leases, generally internal |
| `/agent-profiles` | Versioned Capabilities and Restrictions |
| `/policy-bundles` | Policy versions and metadata |
| `/evidence` | Evidence Register |
| `/validations` | Independent validation cases and verdicts |
| `/events` | Filtered reading or stream of allowed events |
| `/reconciliation-findings` | Inter-system divergences |
| `/audit-exports` | Controlled asynchronous exports |

## 3. Query Conventions

### 3.1 List

```text
GET /v1/work-packages?project_id=...&lot_id=...&execution_status=IN_PROGRESS&limit=50&cursor=...
```

Conceptual response:

```json
{
  "items": [],
  "next_cursor": null,
  "as_of": "2027-01-15T10:12:34.456Z",
  "projection_status": "CURRENT"
}
```

Rules:

- `limit` is limited on the server side;
- the cursor is opaque;
- unauthorized filters do not allow the existence of resources to be inferred;
- `as_of` indicates the freshness of the projection;
- `projection_status` may be `CURRENT`, `LAGGING`, `REBUILDING` or `DIVERGENT`.

### 3.2 Detail and Provenance

```text
GET /v1/work-packages/{work_package_id}
GET /v1/runs/{run_id}
GET /v1/runs/{run_id}/attempts
GET /v1/runs/{run_id}/timeline
GET /v1/runs/{run_id}/evidence
```

Each view exposes relevant source references and a `etag` or version number when the resource can be modified by command.

## 4. Target Commands

The commands return a tracking resource or the existing idempotent result.

Conceptual headers:

```text
Idempotency-Key: opaque-client-key
If-Match: resource-version
X-Correlation-Id: optional-caller-correlation
```

### 4.1 Resolve and validate a contract

```text
POST /v1/contract-resolutions
POST /v1/contracts/{contract_id}/validations
```

Minimum inputs: work package, approved revision, approval reference and expected policy versions.

Results: immutable manifest, structural/semantic findings and readiness. No implicit dispatch.

### 4.2 Create or revoke an authorization

```text
POST /v1/authorizations
POST /v1/authorizations/{authorization_id}:revoke
```

Explicit authorization:

- authorized subject and role;
- action;
- project/repository;
- work package or bounded set;
- contract revision/digest;
- design and implementation base revisions;
- limits;
- effective date and expiration;
- justification and approver;
- constraints on separation of responsibilities.

The Console does not create an authorization from a single click if the authority backend has not confirmed its creation.

### 4.3 Dispatch

```text
POST /v1/runs
```

Conceptual example:

```json
{
  "contract_id": "ctr_01...",
  "authorization_id": "auth_01...",
  "requested_agent_profile": "profile_01...@3",
  "priority": "NORMAL",
  "reason": "Implementation approved for work package F001-WP001"
}
```

Server preconditions:

- valid and non-superseded contract;
- valid authorization at the point of use;
- policy decision `permit`;
- dependencies satisfied;
- absence of incompatible claim;
- compatible profile;
- budgets/quotas available.

Response: `202 Accepted` with `run_id`, `command_id` and initial state. A `201` is possible if creation and persistence are synchronous, but executor startup remains asynchronous.

### 4.4 Cancel, suspend, resume and retry

```text
POST /v1/runs/{run_id}:cancel
POST /v1/attempts/{attempt_id}:suspend
POST /v1/attempts/{attempt_id}:resume
POST /v1/runs/{run_id}:retry
```

Each command requires a reason. `retry` creates a new attempt and indicates whether reauthorization is required. The API refuses to reopen a terminal attempt.

### 4.5 Record a result or evidence

Typically machine-to-machine interfaces:

```text
POST /v1/execution-results
POST /v1/evidence
POST /v1/evidence/{evidence_id}:verify
```

The producer is authenticated as a workload. Recording of metadata does not constitute verification of content.

### 4.6 Request validation

```text
POST /v1/validations
POST /v1/validations/{validation_id}:complete
```

The permitted verdict follows the existing model: `VALIDATED`, `FAILED`, `BLOCKED`, `NEEDS_REWORK`. The permissions prevent the executor from assigning an independent verdict to itself.

### 4.7 Reconciliation and export

```text
POST /v1/reconciliations
POST /v1/reconciliation-findings/{finding_id}:resolve
POST /v1/audit-exports
```

Resolving a finding does not remove the divergence event; it adds the actor, method, justification, and evidence references.

## 5. Command status

For long-running commands:

```text
GET /v1/commands/{command_id}
```

States: `ACCEPTED`, `IN_PROGRESS`, `SUCCEEDED`, `FAILED`, `CANCELLED`, `UNKNOWN`.

`UNKNOWN` reports an ambiguous result requiring lookup/reconciliation; it should not be automatically converted to failure and then replayed.

## 6. Events and Real Time

Target capacity:

```text
GET /v1/events?project_id=...&after=cursor
GET /v1/runs/{run_id}/events?after=cursor
```

The transport can be polling, SSE, WebSocket or broker subscription. The semantics remain:

- recovery by cursor;
- possible duplicates;
- partial order;
- heartbeat;
- access control at each connection and renewal;
- backpressure;
- masking according to role;
- stream retention limit clearly announced.

The Console must be able to switch from real time to paged playback without losing history.

## 7. Error Model

```json
{
  "type": "https://errors.example/policy-denied",
  "title": "Action denied by execution policy",
  "status": 403,
  "code": "POLICY_DENIED",
  "detail": "The requested agent profile is not allowed for this repository.",
  "instance": "command/cmd_01...",
  "correlation_id": "run_01...",
  "retryable": false,
  "findings": [
    {
      "code": "AGENT_PROFILE_NOT_ALLOWED",
      "path": "requested_agent_profile",
      "evidence_ref": "policy-decision/pd_01..."
    }
  ]
}
```

Minimum codes:

- `VALIDATION_FAILED` ;
- `AUTHENTICATION_REQUIRED` ;
- `AUTHORIZATION_DENIED` ;
- `POLICY_DENIED` ;
- `APPROVAL_EXPIRED` / `APPROVAL_REVOKED` ;
- `REVISION_MISMATCH` ;
- `DEPENDENCY_NOT_SATISFIED` ;
- `CLAIM_CONFLICT` ;
- `VERSION_CONFLICT` ;
- `IDEMPOTENCY_CONFLICT` ;
- `RATE_LIMITED` ;
- `UPSTREAM_UNAVAILABLE` ;
- `EVIDENCE_INCOMPLETE` ;
- `PROJECTION_LAGGING` ;
- `INTERNAL_ERROR`.

Internal details, secrets and technical traces are not returned to the client.

## 8. API Authentication and Authorization

- users: federated session or short-term token;
- workloads: strong machine identity and automatic rotation;
- functional scopes supplemented by project/repository/environment attributes;
- reauthentication or step-up for dispatch, revocation, forced cancellation, sensitive policies and exports;
- decisions and refusals logged without exposing secret attributes;
- downloading evidence requires authorization at the time of access, never via public permanent link.

## 9. Compatibility with current contracts

The `execution-contract.schema.json` v1.0 schema remains a reference input. A target adapter must:

1. validate the schema without silently extending it;
2. calculate an immutable identity/digest;
3. resolve external information missing from v1.0: issue, policy versions, distinct design/base revisions, idempotency and provenance;
4. keep the original document;
5. produce a versioned internal manifest without claiming to modify the source contract.

A possible version 2 must be governed as a new contract and provide a compatibility strategy.

## 10. Internal Executor API

Minimal conceptual interface:

```text
capabilities()
start_attempt(attempt_manifest)
get_attempt(attempt_id)
cancel_attempt(attempt_id, reason)
suspend_attempt(attempt_id, reason)
resume_attempt(attempt_id)
stream_events(attempt_id, cursor)
get_result(attempt_id)
health()
```

The manifest passed to the executor contains only the necessary context, temporary secret references, boundaries, and correlation identities. It does not pass human user permissions as reusable credentials.

## 11. API Governance

Before implementation:

- define the owners of domains and resources;
- publish compatibility schemas and examples;
- contract tests for adapters and clients;
- deprecation policy and support window;
- size limits, pagination, rate limits and timeouts;
- classification of fields;
- authorization model per operation;
- ADR on the transport style chosen without modifying the business semantics.
