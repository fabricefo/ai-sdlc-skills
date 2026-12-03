# Security and Observability

## 1. Security goals

The target must guarantee:

- execution only of an approved scope, on identified revisions;
- authorization controls outside the influence of agentic content;
- isolation between projects, runs and attempts;
- confidentiality of secrets, data and evidence;
- integrity and attribution of contracts, events and results;
- ability to stop, revocation and investigation;
- limitation of the impact of a compromised agent, tool, repository or adapter.

## 2. Critical Assets

- approved contracts and manifests;
- approvals, policy bundles and decisions;
- GitLab credentials, registry, cloud, tools and models;
- source code and branches;
- execution workspaces;
- events, logs and evidence;
- agent profiles and tool versions;
- human identities and workloads;
- quotas, budgets and capacity information.

## 3. Trust Boundaries

```mermaid
flowchart LR
    U[User / Browser] -->|unreliable until auth| API[Control API]
    R[Repository & Issues] -->|unreliable content| RES[Context Resolver]
    API -->|verified decision| ORCH[Orchestrator]
    ORCH -->|bounded manifest| EX[Executor]
    EX -->|unreliable code and tools| SB[Sandbox]
    SB -->|controlled egress| EXT[GitLab/registries/tools]
    EX -->|authenticated events| EV[Evidence Plane]
    EV -->|filtered views| API
```

The repository, issues, prompts, model outputs, dependencies and external artifacts are unreliable. Adapters are also boundaries to protect against malformed data, replay and identity confusion.

## 4. Threats and controls

| Threat | Target controls |
|---|---|
| Prompt injection asking to ignore the policy | Policy evaluated outside agent; immutable system instructions; mediated tools; deny by default |
| Contract modified after approval | Revision and digest; approval linked to the digest; revalidation at dispatch |
| Dual dispatch | Idempotency key, atomic claim, business uniqueness constraint and reconciliation |
| Agent that expands the scope | Allowed tasks, bounded paths/permissions, diff detection, stop on deviation |
| Exfiltration of secrets | Ephemeral identities, secret broker, redaction, egress allowlist, no secrets in prompts/logs |
| Lateral movement between projects | Workspace/network/identity isolation, data partitioning, ABAC project |
| Dependency or compromised tool | Pinning, provenance, scans, allowlist, sandbox, download policies |
| False evidence or evidence of another revision | Digest, provenance, verified commit/pipeline and independent validation |
| Self-validating agent | Separation of roles and separate validation service |
| Compromised operator account | MFA/step-up, short session, least privilege, audit, quick revocation |
| External adapter unavailable or inconsistent | Circuit breaker, bounded retry, lookup after timeout, reconciliation |
| Event/Command Replay | Unique IDs, validity windows, nonce/idempotence, producer authentication |
| Deletion or alteration of the audit | Log append-only, strict ACL, backup, sealing as needed |
| Denial of service or cost explosion | Quotas, budgets, queues, backpressure, project limits and kill switch |
| Tenant/project confusion | Explicit security context on each resource and request; isolation tests |

## 5. Identity and access

### 5.1 Users

- federation with corporate identity;
- MFA according to policy;
- RBAC supplemented by project attributes, repository, environment and sensitivity;
- minimum rights by default;
- step-up for high-impact actions;
- periodic recertification of access;
- rare, temporary and audited break-glass access.

### 5.2 Workloads

- unique identity per service and, if possible, per attempt;
- short and renewable credentials;
- mutual authentication or equivalent mechanism;
- no lasting sharing of human tokens;
- permissions per action and resource;
- revocation at the end of the attempt.

### 5.3 Separation of responsibilities

Minimum Policies:

- the author/executor does not grant execution approval himself;
- the executor does not produce the independent validation verdict;
- a policy exception requires an authorized approver and an expiration;
- platform administration roles do not automatically grant access to the content of all repositories or evidence.

## 6. Execution security

- new or attested workspace for each attempt;
- checkout of explicit revisions;
- no reuse of unchecked mutable filesystem;
- non-privileged user;
- minimal filesystem and devices;
- network refused by default with authorized destinations and methods;
- resource and duration limits;
- control of child processes;
- collection of changes and secure destruction;
- quarantine in the event of an incident;
- kill switch per attempt, project and platform.

Sandbox technology is an implementation choice; Verifiable isolation is a target requirement.

## 7. Secrets and data

- secrets stored in a dedicated system, never in the contract or event;
- just-in-time delivery according to workload identity;
- minimum scope, TTL and audience;
- automatable rotation and revocation;
- redaction before ingesting logs/events;
- detection of sensitive patterns;
- data classifications and retention policies;
- encryption in transit and at rest;
- export and download subject to contextual access control.

Any potential leak signal must be able to suspend the run, revoke credentials and open an incident without waiting for the agent to finish.

## 8. Integrity and provenance

The target records:

- digest of the source contract and the resolved manifest;
- identity and version of policies, profiles and executors;
- design/base/implementation revisions;
- evidence digests;
- authenticated producer of events and results;
- trusted timestamps;
- revocation and exception history.

Cryptographic signature, workload attestation or sealed log may be required depending on assurance level; their exact mechanism remains to be decided.

## 9. Audit

Mandatory auditable actions:

- creation, refusal, revocation and expiration of authorization;
- policy decision and exception;
- dispatch, retry, suspension, resumption and cancellation;
- agent or policy bundle profile changes;
- access to sensitive evidence;
- audit export;
- break-glass action;
- manual resolution of a discrepancy;
- validation verdict.

An audit record contains actor, action, resource, time, origin, result, reason, correlation and policy version, without secrets.

## 10. Observability: model

Observability distinguishes three levels:

1. **Business domain**: packages, authorizations, runs, attempts, validations;
2. **Platform**: API, queues, workers, adapters, projections;
3. **Agent/tools**: phases, calls, budgets, errors and deviations.

Technical signals do not replace business events, and vice versa.

### 10.1 Logs

Structured logs with: timestamp, severity, service, environment, project scope, correlation/run/attempt IDs, trace/span IDs, event code and result.

Prohibited: secrets, default raw prompts, file contents, tokens, unnecessary personal data.

### 10.2 Metrics

Categories:

- API: throughput, latency, errors, denials, saturation;
- orchestration: queue depth, age, claims, scheduling latency, retries;
- execution: starts, durations, outcomes, timeout, lost attempts;
- adapters: calls, errors, rate limits, synchronization lag;
- events: ingestion lag, duplicates, dead letters, projection lag;
- evidence: completeness, verification, accessibility;
- security: denials, exceptions, egress refused, secret exposure signals;
- product: lead time per phase, blockages, validation latency, scope deviations.

Any potentially high cardinality metric uses controlled labels; `run_id` and `attempt_id` go in traces/logs, not in all metric series.

### 10.3 Traces

The traces cover a dispatch from the user request to the executor confirmation and connect: API, policy decision, claim, context resolution, scheduler and adapter.

A long attempt may generate multiple traces connected by `run_id`/`attempt_id`, rather than a single infinite trace.

### 10.4 Business events

Events are the basis of timelines and audits. They should not depend on trace sampling.

## 11. Conceptual SLI and SLO

The numerical values must be set after measuring the MVP. The target SLIs are:

| Capacity | SLI |
|---|---|
| Console queries | availability and latency of projection queries |
| Freshness | delay `ingested_at` → visible projection |
| Dispatch | delay from command acceptance → run queued / attempt started |
| Authorization check | proportion of dispatches with verifiable decision at the point of use |
| Events | valid ingestion rate and backlog age |
| Reconciliation | discrepancy detection time |
| Evidence | delay from attempt completion → result and evidence available |
| Cancellation | delay from request → terminal confirmation |
| Audit | proportion of sensitive actions with complete event |

Reliability invariants:

- zero execution accepted without verifiable contract and authorization;
- zero merge or direct deployment authorized by the v1.0 contract;
- any suspected loss of state becomes a visible anomaly;
- no telemetry unavailability transforms an unknown state into success.

## 12. Alerting

Actionable alerts:

- active attempt without heartbeat beyond the threshold;
- claim expired while the executor declares an activity;
- excessive projection lag;
- growing dead-letter backlog;
- persistent GitLab/Factory divergence;
- result without mandatory evidence;
- abnormal rate of policy denials or egress;
- secret exposure signal;
- cost budget or capacity close to the limit;
- massive failure of an agent profile/version.

Each alert has owner, criticality, runbook, closure criteria and link to useful correlations.

## 13. Degraded Modes

- **Console unavailable**: current executions continue according to policy; no permission is assumed.
- **Policy service unavailable**: fail closed for sensitive actions; possible reading depending on authorized cache.
- **Lagging event projection**: freshness banner; sensitive actions reread the authoritative state.
- **GitLab unavailable**: do not invent the MR/pipeline state; suspend the steps that depend on it.
- **Executor disconnected**: status `UNKNOWN/LOST`, possible revocation and reconciliation before retry.
- **Evidence store unavailable**: incomplete result; no `READY_FOR_VALIDATION`.
- **Degraded technical observability**: alert; essential business events remain persisted or dispatch is blocked depending on criticality.

## 14. Pre-production checks

- threat model reviewed by security;
- multi-project isolation tests;
- prompt injection and tool abuse tests;
- replay, duplicate-event, and ambiguous-timeout tests;
- revocation tests during an attempt;
- secret deletion/redaction tests;
- restoration of the log and reconstruction of projections;
- chaos tests adapters/executors;
- review of roles and conflicts of duties;
- incident procedure, kill switch and break-glass exercised;
- retention and audit export compliance verified.
