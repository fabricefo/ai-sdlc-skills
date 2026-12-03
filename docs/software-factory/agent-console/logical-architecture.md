# Logical Architecture

## 1. Overview

The target is organized into four logical planes. A deployable component can implement multiple planes in an MVP, but their responsibilities and data must remain separable.

```mermaid
flowchart TB
    UI[Agent Console / API Clients]

    subgraph CP[Control Plane]
      CMD[Command & Query API]
      AUTH[Authorization & Policy Decision]
      ORCH[Orchestrator / Scheduler]
      CLAIM[Claims, Dependencies & Reconciliation]
    end

    subgraph CXP[Context Plane]
      RES[SDD Context Resolver]
      CAT[Contract & Artifact Catalog]
      INT[GitLab / Repository Adapters]
    end

    subgraph XP[Execution Plane]
      EXE[Executor Gateway]
      WRK[Isolated Workers]
      TOOL[Tool / Model Gateways]
    end

    subgraph EP[Evidence Plane]
      EVT[Event Ingestion & Journal]
      PRJ[Read Models / Projections]
      EVD[Evidence Registry]
      AUD[Audit & Compliance Export]
    end

    UI --> CMD
    CMD --> AUTH
    CMD --> ORCH
    ORCH --> CLAIM
    ORCH --> RES
    RES --> CAT
    RES --> INT
    ORCH --> EXE
    EXE --> WRK
    WRK --> TOOL
    WRK --> EVT
    INT --> EVT
    ORCH --> EVT
    AUTH --> EVT
    EVT --> PRJ
    EVT --> EVD
    PRJ --> CMD
    EVD --> AUD
```

## 2. Cross-Cutting Invariants

1. No run starts without a resolved contract, verified authorization, and positive policy decision.
2. The check is repeated at the point of use; a UI control is never enough.
3. References to approved artifacts are tied to an immutable revision.
4. A run contains one or more attempts; each retry creates a new attempt.
5. Commands are idempotent and events at least deduplicated by identifier.
6. A projection can be recalculated; an audit fact cannot be rewritten.
7. Large binary evidence artifacts remain in a suitable store; the journal maintains their metadata, digest and access control.
8. GitLab, repository, Factory and validation may temporarily diverge; reconciliation makes these differences visible.
9. The Console only receives data necessary for the user's role and context.
10. Architecture decisions, merges and deployments remain outside the implicit authorization of the run.

## 3. Control Plane

The Control Plane makes decisions and orchestrates transitions. It should not directly execute untrusted code.

### 3.1 Command & Query API

Responsibilities:

- expose stable business resources and commands;
- authenticate the caller and propagate their context;
- validate schema, preconditions, idempotency key and optimistic concurrency;
- return the acceptance of a command, not invent its final result;
- serve the necessary projections to the Console.

### 3.2 Authorization & Policy Decision

Responsibilities:

- verify identity, roles, attributes, mandate and separation of responsibilities;
- check the approval: scope, revision, expiration, revocation, issuer;
- evaluate execution policies: isolation, tools, network, secrets, budgets, retry;
- produce an explainable decision with policy version and reasons;
- distinguish `deny`, `permit` and `indeterminate`; the latter blocks sensitive action.

The contents of the repository and issues are unreliable input data, never enforceable policies.

### 3.3 Orchestrator / Scheduler

Responsibilities:

- create runs and attempts;
- choose an executor compatible with the required capabilities;
- respect priorities, quotas and dependencies;
- manage timeouts, suspension, cancellation and retry;
- publish standardized transitions;
- never extrapolate success without confirmed results.

### 3.4 Claims, Dependencies & Reconciliation

Responsibilities:

- acquire an atomic and time-limited claim;
- prevent two incompatible concurrent executions;
- check the dependency completion conditions;
- renew or release leases;
- periodically compare projections, executors, GitLab, and evidence;
- report orphan runs and allow controlled repair.

## 4. Context Plane

The Context Plane assembles the approved context without confusing it with execution state.

### 4.1 SDD Context Resolver

Inputs: work package, issue mapping, contract v1.0 or future version, revision and applicable policies.

Outputs: resolved context manifest containing at least:

- project, lot, feature and package identities;
- design revision and, ultimately, implementation base revision;
- approved files and their digests;
- applicable tasks and ADR;
- quality gates and expected outputs;
- versioned policies and agent profiles;
- blockages or ambiguities detected.

The resolver checks for the existence of commits and files, rejects path traversals, and does not silently follow a mutable branch.

### 4.2 Contract & Artifact Catalog

Logical catalog of contracts, manifests, digests and relationships. It can index artifacts without becoming their source of truth.

Capabilities:

- register an immutable contract identity;
- maintain schema versions;
- find resolved artifacts and policies;
- compare two revisions;
- mark an approval or contract as expired, revoked or superseded without clearing the history.

### 4.3 GitLab / Repository Adapters

Responsibilities:

- read issues, MRs, commits, pipelines and artifacts with minimal permissions;
- publish operational statuses without rewriting the approved intent;
- apply idempotence and reconciliation;
- resist ambiguous timeouts by lookup before retry;
- translate provider statuses to the business model without losing the raw status.

## 5. Execution Plane

The Execution Plane executes untrusted code and tools within explicit limits.

### 5.1 Executor Gateway

Stable interface between orchestrator and execution engines.

Target Capabilities:

- capacity negotiation;
- creation, query, suspension and cancellation of attempts;
- reception or transmission of events;
- recovery of a signed or authenticated result;
- health and availability;
- mapping of provider errors to a common taxonomy.

An adapter can encapsulate an external platform without exposing its proprietary concepts to the central domain.

### 5.2 Isolated Workers

Each attempt is executed in an isolated workspace with:

- controlled checkout of revisions;
- ephemeral machine identity;
- secrets of minimum duration and scope;
- network denied by default or restricted by an allowlist;
- time, cost, CPU, memory and storage limits according to policy;
- logging of sensitive actions;
- destruction or quarantine of the workspace at the end of the attempt.

### 5.3 Tool and Model Gateways

Access to models, tools, package registries and external systems goes through gateways applying:

- authentication of the attempt;
- authorization by tool/action/resource;
- quotas and budgets;
- filtering of sensitive inputs/outputs;
- run/attempt correlation;
- telemetry without secrets.

## 6. Evidence Plane

The Evidence Plane makes facts durable, searchable and auditable.

### 6.1 Event Ingestion & Journal

Responsibilities:

- accept versioned and authenticated events;
- validate envelope, producer, tenant/project and correlations;
- deduplicate by `event_id`;
- preserve the original event and its ingestion time;
- distribute to projections with error recovery.

### 6.2 Read Models / Projections

Views optimized for:

- package portfolio;
- detail of a run;
- timeline of an attempt;
- dependencies;
- budgets and capacities;
- reconciliation anomalies;
- validations and release gates.

A projection displays its `as_of`, its freshness status, and, if necessary, its known divergence from the external source.

### 6.3 Evidence Registry

Evidence register with: type, logical URI, digest, size, classification, associated revision, producer, date, retention and ACL.

Examples: diff, commit, MR, test report, CI artifact, SBOM, filtered log, security report, task coverage and result contract.

The registry does not assume that the URI will remain accessible: it must be able to report evidence that is expired, deleted according to policy, or not verifiable.

### 6.4 Audit & Compliance Export

Produces exports limited by scope and authorization. An export contains:

- selection criteria;
- identity of the requester;
- date and time range;
- events and evidence included/excluded;
- digests and format version;
- redactions applied.

## 7. Agent Console Components

The Console is a client of the system, not its trust engine.

| Logical UI component | Responsibility |
|---|---|
| Portfolio | Filters, multidimensional statuses, dependencies and anomalies |
| Work Package Detail | Scope, tasks, contract, approval, issue and history |
| Dispatch Review | Preconditions, policy decision, limits and strong confirmation |
| Run Timeline | Standardized Events, Steps, Errors, and Freshness |
| Evidence Explorer | Evidence, digests, revisions and links to authority systems |
| Agent/Capacity View | Profiles, versions, compatibilities, health and load |
| Audit View | Search, attributable timeline and export |
| Administration | Versioned policies and profiles, under enhanced rights |

Sensitive actions use a contextualized confirmation explicitly stating package, revision, environment, limits and expected effect.

## 8. Main flows

### 8.1 Preparation and dispatch

```mermaid
flowchart LR
    WP[Work package approved] --> R[Context resolution]
    R --> CV[Contract validation]
    CV --> AV[Approval check]
    AV --> PD[Policy decision]
    PD --> CL[Atomic claim]
    CL --> RUN[Run creation]
    RUN --> AT[Attempt creation]
    AT --> EX[Executor]
```

Each step can block with an explicit reason. The claim is acquired as close as possible to the dispatch and released if the start-up definitely fails.

### 8.2 Result and validation

```mermaid
flowchart LR
    EX[Executor] --> RC[Execution Result Contract]
    RC --> EV[Recording of evidence]
    EV --> CH[Completeness and consistency checks]
    CH --> RV[READY_FOR_VALIDATION]
    RV --> IV[Independent validation]
    IV --> VR[Verdict]
```

### 8.3 Reconciliation

```mermaid
flowchart TB
    P[Internal projection] --> C{Compare}
    F[Factory state] --> C
    G[GitLab state] --> C
    E[Evidence Registry] --> C
    C -->|Compliant| OK[Reconciliation heartbeat]
    C -->|Divergence| A[Anomaly]
    A --> H[Investigation / controlled repair]
```

## 9. Target Domain Model

| Entity | Identity | Main rule |
|---|---|---|
| Project / Repository | stable according to authority system | Do not infer from a simple displayed name |
| Lot / Feature | Stable SDD IDs | Preserve retired IDs |
| Work Package | Current `Fnnn-WPnnn` | Consistent task scope and explicit dependencies |
| Execution Contract | future `contract_id` + revision | Immutable once authorized |
| Approval | `approval_id` | Scope, revision, issuer, validity and revocation |
| Run | `run_id` | A business request for execution |
| Attempt | `attempt_id` | A concrete execution; history is never overwritten |
| Claim | `claim_id` | Atomic lease on a work unit |
| Agent Profile | ID + version | Capabilities and restrictions resolved at dispatch |
| Policy Bundle | ID + version | Repeatable decision |
| Evidence | `evidence_id` | Digest and link to a revision/producer |
| Validation | `validation_id` | Independent verdict linked to evidence |

## 10. Target versus implementation choice

| Target need | Implementation options to be evaluated, not decided |
|---|---|
| Durable journal | Event store, log append-only, tables with outbox |
| Asynchronous commands | Broker, queue, workflow engine, transactional database |
| Streaming UI | SSE, WebSocket, incremental polling |
| Projections | SQL, document store, search index, cache |
| Policy decision | Dedicated engine, internal service, compiled rules |
| Isolation | VM, container, sandbox, external runner |
| Identity | OIDC/SAML, workload identity, internal PKI |
| Evidence storage | Object store, GitLab artifacts, document storage |
| Deployment | Initial modular monolith or separate services |

A simpler implementation is acceptable for the MVP if it maintains logical boundaries, identifiers, auditability, and evolvability.
