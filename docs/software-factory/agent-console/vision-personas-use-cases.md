# Vision, Personas, and Use Cases

## 1. Product vision

The target Software Factory transforms approved SDD work packages into bounded, observable and verifiable agentic executions. The Agent Console provides product, architecture, delivery, security and operations teams with a common view of:

- what is ready but not yet authorized;
- what was authorized, by whom, for what scope and which revision;
- what each agent is executing;
- the resources, tools and policies applied;
- the results, deviations, errors and evidence produced;
- the human steps still required before validation, merge or release.

The value proposition is not “see an agent writing code in real time”. It is to **make agentic execution governable and explainable from end to end**.

## 2. Problem to solve

Current SDD artifacts describe the intent and conditions of handoff. A future Factory must resolve additional responsibilities: atomic claiming of work, authorization, scheduling, isolation, recovery, evidence collection, GitLab sync, error handling, and exposing a consistent view to humans.

Without a common model:

- a GitLab label can be confused with an authorization;
- an execution may read a different revision than the one that was approved;
- a retry can hide a previous attempt;
- a “success” status may not be linked to evidence;
- a Console can become a second source of contradictory truth;
- a malicious instruction in a repository or issue can influence controls that should be deterministic.

## 3. Expected Outcomes

### For the organization

- reduce the risk of execution outside the scope;
- shorten the diagnosis of failures and blockages;
- have a complete audit trail;
- compare execution platforms on common contracts;
- measure delivery flow without reducing quality to agent speed.

### For teams

- know the next authorized action;
- understand why a package is blocked;
- follow an attempt without directly accessing the infrastructure;
- find the exact evidence linked to a revision;
- intervene in a limited manner: approve, cancel, retry, request clarification or open a validation.

## 4. Non-Goals

The target does not aim to:

- replace GitLab as a tool for managing code, issues, MR and pipelines;
- silently edit approved specifications, plans, ADRs or tasks;
- automatically authorize a merge or deployment to production;
- provide a general terminal in the browser;
- expose internal prompts, secrets or sensitive data by default;
- declare a compliant implementation based solely on the status of the agent;
- become a generic orchestrator of all business workflows in the MVP;
- impose a model, agent or infrastructure provider.

## 5. Personas

| Persona | Responsibilities | Main needs | Typical permitted actions |
|---|---|---|---|
| Product Owner / lot owner | Owns the scope and priorities | See readiness, dependencies, progress and functional gaps | Consult, comment, send back for clarification; approve only if mandated |
| Architect / Design Authority | Protects architectural decisions and boundaries | Identify applicable ADRs, scope drift and decision requests | Block for arbitration, assess a deviation, approve a decision outside the Console according to governance |
| Delivery Manager | Coordinates packages, capabilities and dependencies | View portfolio, queue, claims, deadlines and blocks | Prioritize, request dispatch, cancel according to policy |
| Developer / Reviewer | Reviews product change | Quickly access the contract, diff, tests and deviations | View, comment, and act in GitLab |
| Independent validator | Assesses compliance with approved intent | Connect requirements, scenarios, tasks, commits and evidence | Produce a validation verdict; does not modify run evidence |
| Security / Compliance | Controls authorization, access and audit | See enforced policies, exceptions, secrets, network and sensitive events | Consult the audit, suspend/revoke according to mandate, request investigation |
| Platform / Factory Operator | Operates the platform | Health, capacity, errors, workers, queues and control evidence | Quarantine, cancel, perform technical retries within defined bounds |
| Agent Developer / Maintainer | Maintains agent profiles and tools | Understanding performance, tool errors and compatibilities | Publish a profile version via approved process; never modify a run in progress |
| Auditor | Verifies after the fact | Reconstruct who did what, when, on what basis | Read-only access to controlled views and exports |

The same user can have several roles, but the effective rights must respect the separation of responsibilities and conflicts of duties defined by policy.

## 6. Priority use cases

### UC-01 — Explore work portfolio

The user filters by product, repository, lot, feature, work package, status, agent or period. The Console displays readiness, publication, authorization, execution, and validation statuses separately.

**Expected Result:** no single color or label hides the different status axes.

### UC-02 — Understand a work package

The user opens a detailed view containing authorized tasks, dependencies, GitLab issue, contract, revision, ADR, quality gates, decision history and associated runs.

**Expected Result:** each piece of data indicates its source and freshness.

### UC-03 — Check before dispatch

A decision maker views the contract, its digest, approval, revision, dependencies, execution limits, and policy controls. The Console presents deterministic blocks before any command.

**Expected Result:** Dispatch is impossible if a mandatory prerequisite is missing or the approval is expired/revoked.

### UC-04 — Authorize and submit an execution

An authorized user issues an authorization linked to the scope and the revision, then an idempotent dispatch command. The system creates a run, acquires a claim and schedules a first attempt.

**Expected Result:** double-click, network retry or duplicate event do not create two active runs for the same mandate.

### UC-05 — Track an attempt

The user sees the standardized timeline: workspace preparation, context resolution, agent startup, synthesized tool calls, state changes, budget consumption, checkpoints and errors.

**Expected Result:** the real-time view can be reconstructed from persisted facts; sensitive data is hidden.

### UC-06 — Cancel or suspend

An authorized operator requests a cancellation or suspension with cause. The request is distinguished from its actual effect and the attempt converges to a terminal or suspended state.

**Expected Result:** the Console does not pretend that a run is canceled before confirmation by the executor.

### UC-07 — Handle failure and retry

The user views the failure category, evidence, remaining budget and contract limits. If policy allows, a new attempt is created without rewriting the history.

**Expected Result:** attempt N+1 references the same authorization or a new authorization depending on the cause and policy.

### UC-08 — Review results and deviations

The Factory publishes the implementation commit, MR, pipeline, tests, task coverage and deviations. The Console checks references for consistency and flags missing evidence.

**Expected Result:** “Agent completed” does not equal `READY_FOR_VALIDATION` without a complete execution result contract.

### UC-09 — Start independent validation

The validator receives the input contract and the execution result, then relates its verdict to the revision actually tested.

**Expected Result:** validation is a separate domain and status from execution.

### UC-10 — Audit a decision

An auditor searches for a work package or run and obtains the chain: approved artifacts, approval, commands, events, identities, policies, result, and verdict.

**Expected Result:** the export is timestamped, filtered according to rights and verifiable.

### UC-11 — Reconstruct after incident

An operator starts from the persistent history, compares the events with the state of the Factory and GitLab, then corrects the projections without altering the original facts.

**Expected Result:** a reconciliation procedure detects orphaned, divergent or incomplete states.

### UC-12 — Administer policies and profiles

An administrator publishes a new policy or agent profile version through a controlled process. Existing runs keep the resolved versions at dispatch.

**Expected Result:** no global mutable modification retroactively changes the meaning of a run.

## 7. Nominal workflow

```mermaid
sequenceDiagram
    participant U as Authorized user
    participant C as Agent Console
    participant P as Policy/Authorization
    participant O as Factory Orchestrator
    participant X as Executor
    participant G as GitLab/CI
    participant V as Independent validation

    U->>C: Open a work package
    C->>P: Check readiness, approval and policy
    P-->>C: Authorizable + controls
    U->>C: Authorize then dispatch
    C->>O: Idempotent command
    O->>P: Point-of-use revalidation
    P-->>O: Permit
    O->>X: Create isolated attempt
    X-->>C: Progress events
    X->>G: Push branch/create MR
    G-->>O: Pipeline and artifacts
    O-->>C: Execution result
    C->>V: Validation package
    V-->>C: Independent verdict
```

The Console supports the workflow but does not replace backend authorization verification, GitLab protections, or independent acceptance.

## 8. Success indicators

Product metrics should avoid encouraging autonomy at the expense of security.

- proportion of runs linked to a valid contract, authorization and revision: target 100%;
- proportion of results with complete mandatory evidence;
- median time to detect and explain a blockage;
- rate of duplicate commands absorbed without duplicate effects;
- time between end of execution and availability of evidence;
- rate of divergent states detected by reconciliation;
- rate of scope deviations and unauthorized architectural decisions;
- median time until validation, separated from execution time;
- coverage of the traceability chain: requirement → task → package → run → evidence.

The number of lines produced, the volume of LLM calls or the “agent success” rate do not alone constitute indicators of value or compliance.
