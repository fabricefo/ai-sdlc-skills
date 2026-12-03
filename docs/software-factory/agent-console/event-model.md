# Event Model

## 1. Objectives

The event model provides a common language between Console, orchestrator, executors, GitLab, policy service and evidence registry. It is used to:

- reconstruct the visible state;
- correlate a human action with its effects;
- diagnose errors and discrepancies;
- trigger projections and integrations;
- produce an audit trail;
- decouple the business target from provider protocols.

An event affirms a past fact. An action request is a **command**, not an event.

## 2. Target envelope

Conceptual example; the final serialization format remains to be decided.

```json
{
  "spec_version": "1.0",
  "event_id": "evt_01...",
  "event_type": "factory.attempt.started",
  "event_version": 1,
  "occurred_at": "2027-01-15T10:12:34.123Z",
  "ingested_at": "2027-01-15T10:12:34.456Z",
  "producer": {
    "service": "executor-gateway",
    "instance": "opaque-instance-id"
  },
  "subject": "attempt/att_01...",
  "project_id": "project_01...",
  "repository_id": "repository_01...",
  "correlation_id": "run_01...",
  "causation_id": "cmd_01...",
  "trace_id": "trace-id",
  "actor": {
    "type": "workload",
    "id": "executor-profile/version"
  },
  "classification": "internal",
  "data": {}
}
```

### Required fields

| Field | Semantics |
|---|---|
| `spec_version` | Envelope version |
| `event_id` | Global deduplication identifier |
| `event_type` | Stable past-tense name |
| `event_version` | Payload version for this type |
| `occurred_at` | Time declared by producer |
| `ingested_at` | Time assigned by trusted ingestion |
| `producer` | Service or adapter transmitter |
| `subject` | Mainly affected resource |
| `project_id` | Security and query boundary |
| `correlation_id` | Run, workflow or interaction gathering facts |
| `data` | Versioned Payload |

Actor, repository, contract, run, and attempt IDs are opaque in the target API. SDD and GitLab IDs remain exposed as separate business references.

## 3. Naming and versioning rules

- Recommended format: `<domain>.<resource>.<past-tense-fact>`.
- A compatible change adds an optional field.
- An incompatible change increments `event_version`.
- The meaning of a published type/version never changes.
- Consumers ignore unknown fields but refuse an incompatible version if they cannot process it reliably.
- Supplier statuses are kept in a namespaced field without contaminating business statuses.

## 4. Target taxonomy

### 4.1 Context and contract

| Event | Fact |
|---|---|
| `context.resolution.started` | Resolution initiated for a given revision |
| `context.resolution.completed` | Context manifest created |
| `context.resolution.blocked` | Missing, ambiguous or invalid reference |
| `contract.registered` | Registered immutable contract |
| `contract.validation.passed` | Structural and semantic checks passed |
| `contract.validation.failed` | Invalid contract with findings |
| `contract.invalidated` | Approved input changed or authorization become invalid |

### 4.2 Authorization and policy

| Event | Fact |
|---|---|
| `authorization.granted` | Explicit mandate issued for scope/revision |
| `authorization.denied` | Request refused |
| `authorization.revoked` | Previously valid mandate revoked |
| `authorization.expired` | End of validity reached |
| `policy.evaluation.completed` | Decision and policy version recorded |
| `policy.exception.approved` | Bounded exception approved outside agent |

### 4.3 Claim, run and attempt

| Event | Fact |
|---|---|
| `factory.claim.acquired` | Atomic lease obtained |
| `factory.claim.renewed` | Extended lease |
| `factory.claim.released` | Claim released |
| `factory.claim.expired` | Claim lost without renewal |
| `factory.run.created` | Durable run created |
| `factory.run.queued` | Eligible run placed in the queue |
| `factory.run.cancel.requested` | Cancellation request accepted |
| `factory.run.cancelled` | Cancellation actually confirmed |
| `factory.run.completed` | Run completed with contractual result |
| `factory.run.failed` | Run terminal without acceptable result |
| `factory.attempt.created` | New attempt created |
| `factory.attempt.started` | Executor confirmed startup |
| `factory.attempt.suspended` | Suspension confirmed |
| `factory.attempt.resumed` | Resumption confirmed |
| `factory.attempt.timed_out` | Time limit reached |
| `factory.attempt.failed` | Attempt ended in error |
| `factory.attempt.completed` | Attempt completed and result submitted |

A cancellation request does not immediately change the terminal state. The system may display “cancellation requested” until confirmation is received.

### 4.4 Agentic activity

| Event | Fact |
|---|---|
| `agent.session.started` | Agent session linked to an attempt started |
| `agent.phase.changed` | Normalized phase changed |
| `agent.tool.requested` | Tool call requested |
| `agent.tool.completed` | Call completed with summarized result |
| `agent.tool.denied` | Gateway declined action |
| `agent.checkpoint.created` | Checkpoint or persistent summary created |
| `agent.deviation.detected` | Scope, decision or policy gap detected |
| `agent.clarification.requested` | Work stopped for missing information |

Prompts, raw output, and tool arguments are not included by default. The events contain a summary, classification and a secure reference if retention is authorized.

### 4.5 Evidence, GitLab and validation

| Event | Fact |
|---|---|
| `evidence.registered` | Saved metadata and digest |
| `evidence.verification.passed` | Verified digest, provenance and revision |
| `evidence.verification.failed` | Inconsistent or inaccessible evidence |
| `gitlab.merge_request.linked` | Verified MR linked to run |
| `gitlab.pipeline.started` | Associated pipeline started |
| `gitlab.pipeline.completed` | Completed pipeline with raw and normalized status |
| `execution.result.registered` | Recorded results contract |
| `validation.requested` | File sent for independent validation |
| `validation.completed` | Validation verdict published |
| `release.readiness.changed` | Recalculated release projection |

### 4.6 Operations and audit

| Event | Fact |
|---|---|
| `projection.rebuilt` | Projection reconstructed up to a given position |
| `reconciliation.started` | Comparison with external sources initiated |
| `reconciliation.divergence.detected` | Explicit deviation detected |
| `reconciliation.divergence.resolved` | Gap resolved with method and actor |
| `security.access.denied` | Sensitive access denied |
| `security.secret.exposure.suspected` | Potential leak signal |
| `audit.export.created` | Export generated with scope and redactions |

## 5. Derived state

States are projections of facts, not arbitrarily editable fields.

### 5.1 Run

```mermaid
stateDiagram-v2
    [*] --> QUEUED
    QUEUED --> IN_PROGRESS: attempt started
    QUEUED --> CANCELLED: cancellation confirmed
    IN_PROGRESS --> IN_PROGRESS: retry authorized
    IN_PROGRESS --> READY_FOR_VALIDATION: complete result
    IN_PROGRESS --> FAILED: terminal failure
    IN_PROGRESS --> CANCELLED: cancellation confirmed
    READY_FOR_VALIDATION --> [*]
    FAILED --> [*]
    CANCELLED --> [*]
```

Event reduction rules must remain aligned with `../../methodology/status-model.md`. `READY_FOR_VALIDATION` means that the required execution evidence is present, not that the requirements are validated.

### 5.2 Attempt

Minimum target states: `CREATED`, `STARTING`, `RUNNING`, `SUSPENDED`, `COMPLETED`, `FAILED`, `TIMED_OUT`, `CANCELLED`, `LOST`.

`LOST` represents a lack of confirmation beyond lease/heartbeat times; it triggers reconciliation before retry.

## 6. Ordering, idempotency, and concurrency

- Only a partial order is guaranteed overall.
- Each producer maintains a monotonic `producer_sequence` when possible.
- Transitions of a resource use an expected version or a concurrency token.
- Ingestion accepts duplicates but deduplicates them by `event_id`.
- Consumers are idempotent.
- Late events remain recorded; reducers determine whether they further modify the projection.
- A command has a `command_id` and a `idempotency_key` limited to an actor, an action and a resource.
- A command timeout is ambiguous: the client rereads the status or the command result before retransmitting.

## 7. Causality

- `correlation_id` groups the business path, generally `run_id`.
- `causation_id` references the command or event directly responsible.
- `trace_id` is used for technical telemetry and can be renewed between systems; it does not replace business identifiers.
- A user action records the human identity and, if delegation, the identity of the service that executed it.

## 8. Sensitive data

Events must not contain:

- tokens, passwords, private keys or secrets;
- full file contents by default;
- raw unfiltered prompts and responses;
- environment variables;
- unnecessary personal data;
- long-lived pre-signed URLs.

Payloads carry a classification. Sensitive references are opaque, time-limited and subject to access control at the time of reading.

## 9. Retention and integrity

Target policy:

- business log and audit: retention in accordance with project obligations;
- detailed telemetry: shorter duration and sampling possible;
- evidence: retention according to type, classification, release and legal obligations;
- deletion events: retain evidence that data was deleted according to policy without retaining its content;
- trusted timestamp at ingestion;
- integrity checks by digest and, if required, signature or sealing chain.

The exact durations are implementation and compliance decisions, not constants of this architecture.

## 10. Minimum MVP Projections

1. **Work package summary**: readiness, authorization, current run, validation.
2. **Run detail**: contract, attempts, status, budgets, result.
3. **Attempt timeline**: events filtered and ordered with freshness metadata.
4. **Evidence matrix**: expected output → evidence → verification.
5. **Dependency view**: prerequisite packages and conditions met.
6. **Reconciliation anomalies**: divergence, criticality, owner, age.
7. **Audit trail**: sensitive actions and policy decisions.

## 11. Proposed Result Contract

The target requires a versioned output contract, separate from run events and run status. Conceptual fields:

- `result_contract_id`, `schema_version` ;
- `input_contract_id` and digest;
- `run_id`, `attempt_id`, executor and versioned profile;
- design revision, implementation base revision and implementation revision;
- MR, branch and pipeline verified;
- covered, uncovered, or deviated tasks;
- quality gates and results;
- evidence references with digests;
- budget consumption;
- deviations, clarifications and missing decisions;
- terminal technical outcome;
- provenance and integrity.

This contract must be the defined in a separate schema and version governance before implementation.
