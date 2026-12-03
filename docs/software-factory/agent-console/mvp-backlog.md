# MVP and Backlog

## 1. Definition of MVP

The MVP demonstrates that an approved SDD work package can be:

1. discovered and displayed with its provenance;
2. resolved into an immutable contract on an exact revision;
3. controlled and explicitly authorized;
4. dispatched only once to a Factory adapter;
5. tracked by runs, attempts and events;
6. reconciled with an MR, a commit, a pipeline and evidence;
7. submitted for independent validation;
8. audited from start to finish.

The MVP remains supervised: no automatic merge, no deployment, no editing of approved artifacts, no autonomous architecture decisions.

## 2. MVP Scope

### Included

- a pilot project/repository and a GitLab adapter;
- ingestion of `work-packages.json`, `issue-mapping.json` and contracts v1.0;
- structural and semantic validation;
- contract register with digest;
- explicit authorization limited and verifiable;
- Commands/requests API;
- atomic claim and idempotence;
- an executor/Factory adapter;
- runs and attempts with cancellation and limited retry;
- standardized timeline;
- register of evidence and minimum execution result;
- Portfolio, Work Package, Run, Evidence and Audit views;
- Minimal RBAC/ABAC, audit and redaction;
- basic observability and reconciliation.

### Excluded

- intelligent multi-factory and optimized routing;
- complete graphic administration of policies;
- complex multi-agent orchestration;
- editing code or terminal in the Console;
- automatic merge, tag, release or deployment;
- advanced billing;
- predictive analytics;
- generic third-party plugins;
- automatic migration of the v1.0 contract to a future v2;
- mobile application.

## 3. MVP Exit Criteria

- all pilot executions are linked to contract, authorization, run and attempt;
- a double dispatch does not produce two active runs;
- an invalid revision or approval blocks before executor;
- the readiness, execution and validation statuses are visible separately;
- the cancellation is displayed as requested then confirmed;
- the mandatory evidence are checked before `READY_FOR_VALIDATION`;
- sensitive actions are auditable;
- a projection can be reconstructed from the persisted facts;
- a GitLab/Factory divergence is detected and visible;
- no known secrets appear in events, logs or views;
- an end-to-end demonstration and a failure/recovery exercise are successful.

## 4. Prioritized backlog

Priorities: **P0** essential for MVP, **P1** necessary before generalization, **P2** evolution.

---

## Epic E1 — SDD catalog and provenance

**Objective:** make work units and their source searchable without creating a new documentary authority.

### US-E1-01 — Import work packages — P0

**As** Delivery Manager, **I want** to import approved work packages **in order to** see the executable scope.

**Acceptance Criteria**

- Given a valid `work-packages.json`, when the import is executed, then each package is indexed with lot, feature, tasks and dependencies.
- A duplicate ID, unknown dependency, or cycle produces an explicit finding and blocks the affected package.
- The source document, its revision and its digest are preserved.
- The import does not modify the source file.

### US-E1-02 — Connect GitLab issues — P0

**As a** Console user, **I want** to see the issue corresponding to the package **in order to** access operational monitoring.

**Acceptance Criteria**

- The mapping is validated against the schema and verified by GitLab reading.
- Project and IID are displayed as separate references from the work package ID.
- An missing or inaccessible issue is indicated without creating a link.
- An ambiguous timeout triggers a lookup before retry.

### US-E1-03 — Show provenance — P0

**Acceptance Criteria**

- The detail view displays repository, revision, artifact paths and available digests.
- Each derived field indicates its source and the date `as_of`.
- A divergent or obsolete source is visually indicated.

---

## Epic E2 — Contracts and context resolution

**Goal:** produce immutable, complete, and verifiable input for execution.

### US-E2-01 — Register a contract v1.0 — P0

**Acceptance Criteria**

- The document is validated with `execution-contract.schema.json` without silent extensions.
- The original document is preserved with digest and immutable identity.
- A schema error indicates field, rule and severity.
- No invalid contract can be authorized or dispatched.

### US-E2-02 — Resolve artifacts at the revision — P0

**Acceptance Criteria**

- The commit exists and each path is a tracked file at this revision.
- Absolute paths, traversals and non-repository references are rejected.
- ADRs, tasks and dependencies are reconciled with sources.
- The resulting manifest is immutable and versioned.

### US-E2-03 — Distinguish design and implementation base revisions — P1

**Acceptance Criteria**

- The two revisions are represented separately in the target manifest.
- Their compatibility is checked or marked `BLOCKED`.
- Implicit use of the current branch is prohibited.

### US-E2-04 — Invalidate a contract that has become stale — P0

**Acceptance Criteria**

- An applicable modification, revocation or expiration creates an invalidation event.
- An invalidated contract remains viewable but can no longer be dispatched.
- Runs already started are flagged for decision according to policy; they are not silently requalified.

---

## Epic E3 — Identity, authorization and policies

**Objective:** to ensure that every sensitive action is authenticated, authorized and explainable.

### US-E3-01 — Authenticate users — P0

**Acceptance Criteria**

- An unauthenticated user cannot view any project data.
- The session has a limited duration and can be revoked.
- The identity displayed in the audit corresponds to the federated identity.

### US-E3-02 — Apply rights by project and action — P0

**Acceptance Criteria**

- Read, dispatch, cancel, validate and audit have separate permissions.
- Lists and searches do not reveal out-of-scope resources.
- The backend reevaluates the authorization; hiding a button does not constitute control.

### US-E3-03 — Create a bounded authorization — P0

**Acceptance Criteria**

- Authorization reference scope, contract/digest, revisions, limits, approver, dates and justification.
- An authorization that has expired, been revoked or relates to another revision is refused.
- Creation and revocation are audited.

### US-E3-04 — Evaluate dispatch policy — P0

**Acceptance Criteria**

- The decision includes policy version, result and reasons.
- `deny` and `indeterminate` block dispatch.
- The content of the repository or issue cannot modify the evaluated policy.

### US-E3-05 — Handle a bounded exception — P1

**Acceptance Criteria**

- The exception has owner, scope, justification, compensating controls and expiration.
- It cannot authorize direct merge or deployment if these actions remain prohibited by higher governance.
- It appears in the audit record and run view.

---

## Epic E4 — Orchestration, claims and dependencies

**Goal:** Create and schedule exactly one authorized execution.

### US-E4-01 — Dispatch idempotently — P0

**Acceptance Criteria**

- Two requests with the same idempotency key and the same payload return the same result.
- The same key with a different payload returns `IDEMPOTENCY_CONFLICT`.
- A network retry after timeout consults the status before creating a new run.

### US-E4-02 — Acquire an atomic claim — P0

**Acceptance Criteria**

- Only one incompatible claim can be active for the same package/mandate.
- The claim has lease, renewal and expiration.
- A loss of claim during the activity creates a critical divergence.

### US-E4-03 — Respect dependencies — P0

**Acceptance Criteria**

- A package is only scheduled if its dependency conditions are satisfied.
- A closed issue alone is not considered sufficient evidence.
- The blocking reason and prerequisite packages are displayed.

### US-E4-04 — Select a compatible executor — P0

**Acceptance Criteria**

- Required capabilities are compared to declared capabilities.
- An incompatibility produces a finding, not a silent fallback.
- The profile and its version are frozen in the attempt.

### US-E4-05 — Prioritize and apply quotas — P1

**Acceptance Criteria**

- Priorities do not bypass permissions and dependencies.
- Quotas can be explained by project and capacity.
- Starvation is measured and reported.

---

## Epic E5 — Execution and attempt lifecycle

**Goal:** Run in an isolated environment and retain each attempt.

### US-E5-01 — Start an isolated attempt — P0

**Acceptance Criteria**

- The executor confirms workspace, revisions, profile, limits and attempt identity.
- No secrets are included in plain text in the manifest or events.
- The status only changes to `RUNNING` after confirmation from the executor.

### US-E5-02 — Receive heartbeats and events — P0

**Acceptance Criteria**

- Events are authenticated, validated and deduplicated.
- The latest heartbeat and freshness are visible.
- An absence beyond the threshold marks the `LOST` or suspicious attempt and triggers reconciliation.

### US-E5-03 — Cancel attempt — P0

**Acceptance Criteria**

- The user provides a reason and has the required right.
- The Console distinguishes between cancellation request and confirmation.
- Temporary credentials are revoked upon confirmation or according to emergency procedure.
- Cancellation is idempotent.

### US-E5-04 — Bounded retry — P0

**Acceptance Criteria**

- A new attempt is created; the old one remains unchanged.
- Maximum number, budget and cause are controlled.
- A case involving scope/revision/policy requires reauthorization.

### US-E5-05 — Suspend and resume — P1

**Acceptance Criteria**

- The executor explicitly declares to support the capability.
- Suspension does not silently extend budgets or credentials.
- Resuming rechecks sensitive conditions.

---

## Epic E6 — Agent Console

**Goal:** to provide a readable, secure and actionable view without becoming a source of authority.

### US-E6-01 — Multidimensional portfolio — P0

**Acceptance Criteria**

- The readiness, publication, authorization, execution and validation statuses are displayed separately.
- Filters by project, lot, feature, package and status can be combined.
- Freshness and discrepancies are visible.
- Keyboard accessibility and labels not based solely on color are checked.

### US-E6-02 — Work package details — P0

**Acceptance Criteria**

- The page includes scope, tasks, dependencies, issue, contract, revision, approval and runs.
- External links clearly indicate the authority system.
- Unavailable actions present the blocking reason.

### US-E6-03 — Review before dispatch — P0

**Acceptance Criteria**

- Confirmation displays package, revisions, profile, limits and expected outputs.
- The user must confirm the action and, according to policy, perform a step-up.
- The preconditions are reread on the server side at dispatch time.

### US-E6-04 — Run timeline — P0

**Acceptance Criteria**

- The timeline resumes after reconnection via cursor.
- Duplicates are not displayed twice.
- Events can be grouped by attempt and category.
- Sensitive data is hidden according to role.

### US-E6-05 — Evidence view — P0

**Acceptance Criteria**

- Each expected output indicates evidence absent, recorded or verified.
- Digest, producer, revision, and classification are visible according to rights.
- Expired or inaccessible links are reported.

### US-E6-06 — Capacity and Agent View — P1

**Acceptance Criteria**

- The Console displays profiles/versions, capabilities, availability and aggregated load.
- It does not reveal unnecessary secrets or infrastructure details.
- A deprecated profile remains visible in the run history.

---

## Epic E7 — Events, Projections, and Real Time

**Goal:** build reliable views from durable facts.

### US-E7-01 — Versioned ingestion — P0

**Acceptance Criteria**

- The envelope, the producer and the project scope are validated.
- Duplicate `event_id` does not apply the effect twice.
- An incompatible version is quarantined with alert.

### US-E7-02 — Project run state — P0

**Acceptance Criteria**

- Reducers have tests covering normal, late and invalid transitions.
- A projection can be reconstructed from the log.
- `as_of` and lag are exposed.

### US-E7-03 — Stream to Console — P0

**Acceptance Criteria**

- Reconnect with cursor without known loss in retention window.
- Backpressure and heartbeat are managed.
- Permissions are re-evaluated at connection and depending on session duration.

### US-E7-04 — Dead letter and controlled replay — P1

**Acceptance Criteria**

- Invalid events do not block the entire partition/projection.
- The replay is authorized, audited and idempotent.
- The correction preserves the original event.

---

## Epic E8 — Results, evidence and validation

**Goal:** connect the technical end of execution to verifiable evidence and separate validation.

### US-E8-01 — Register a minimum results contract — P0

**Acceptance Criteria**

- The result references input contract, run, attempt and revisions.
- MR, commit, pipeline, task coverage and deviations are represented.
- The result is immutable; a fix creates a new linked version.

### US-E8-02 — Verify the evidence — P0

**Acceptance Criteria**

- Digests and references are controlled.
- The commit/pipeline corresponds to the implementation revision.
- Missing or inconsistent evidence blocks `READY_FOR_VALIDATION`.
- Large evidence artifacts are not copied into the event.

### US-E8-03 — Calculate task coverage — P0

**Acceptance Criteria**

- Each authorized task is covered, deviated or explicitly not carried out.
- An out-of-scope task is flagged as a deviation.
- The calculation preserves the evidence links.

### US-E8-04 — Request independent validation — P0

**Acceptance Criteria**

- Only a complete result can open the validation case, unless explicitly requested `BLOCKED`.
- The validator accesses the contract, diff and evidence of the exact revision.
- The executor cannot publish the independent verdict.

### US-E8-05 — Publish the verdict — P0

**Acceptance Criteria**

- The verdict is `VALIDATED`, `FAILED`, `BLOCKED` or `NEEDS_REWORK`.
- It references requirements/scenarios and evidence.
- It does not automatically trigger merge or release.

---

## Epic E9 — GitLab and reconciliation

**Objective:** maintain a consistent view without confusing GitLab and the Factory.

### US-E9-01 — Synchronize MR and pipeline — P0

**Acceptance Criteria**

- MR and pipeline are verified via GitLab API.
- Raw and normalized statuses are preserved.
- A GitLab event is treated as a notification, not an authorization.

### US-E9-02 — Publish operational status — P1

**Acceptance Criteria**

- Updates are idempotent and non-destructive.
- No unmanaged human comments, assignments or labels are overwritten.
- The Factory source is identifiable.

### US-E9-03 — Detect discrepancies — P0

**Acceptance Criteria**

- Reconciliation compares run, attempt, MR, pipeline and evidence.
- Each divergence has type, criticality, first_seen, last_seen and owner.
- Critical divergence prevents dependent transitions.

### US-E9-04 — Resolve a discrepancy — P1

**Acceptance Criteria**

- The resolution requires a method, actor, justification, and evidence.
- The original facts remain unchanged.
- A projection repair can be replayed and audited.

---

## Epic E10 — Security, Audit and Compliance

**Objective:** to make controls verifiable and limit the impact of a compromise.

### US-E10-01 — Hide secrets and sensitive data — P0

**Acceptance Criteria**

- Ingestion pipelines apply redaction before searchable persistence.
- Tests with canary secrets prove the absence in UI, logs and events.
- A leak signal triggers alert and revocation procedure.

### US-E10-02 — Log sensitive actions — P0

**Acceptance Criteria**

- Dispatch, cancel, retry, authorization, policy exception, sensitive evidence and verdict are auditable.
- Audit contains actor, action, resource, result, reason and correlation.
- The standard user cannot alter the entries.

### US-E10-03 — Audit export — P1

**Acceptance Criteria**

- The export is asynchronous, bounded and controlled by rights.
- It contains criteria, period, masking, format version and digest.
- Its creation and downloading are themselves audited.

### US-E10-04 — Kill switch — P0

**Acceptance Criteria**

- An authorized operator can block new dispatches by project or platform.
- Active runs follow an explicit policy: continue, pause or cancel.
- Activation and lifting require reason and are audited.

### US-E10-05 — Retention and deletion — P1

**Acceptance Criteria**

- Policies differ between audit, telemetry and evidence.
- An authorized deletion retains minimal evidence of the operation.
- Projections and caches respect deletion.

---

## Epic E11 — Observability and Operations

**Objective:** operate the system and diagnose its failure modes.

### US-E11-01 — Correlate an execution — P0

**Acceptance Criteria**

- `run_id`, `attempt_id`, `command_id` and trace are linked in the observation tools.
- Console provides a controlled link to diagnostics for operators.
- High cardinality IDs do not degrade the metrics.

### US-E11-02 — Measure essential SLIs — P0

**Acceptance Criteria**

- The following are measured: API, projection lag, queue age, dispatch latency, lost attempts, evidence delay and reconciliation delay.
- The dashboards indicate the definition and source of each SLI.
- A missing metric is interpreted as zero.

### US-E11-03 — Alerts and runbooks — P0

**Acceptance Criteria**

- Each critical alert has owner, threshold, runbook and closing criteria.
- Alerts are tested by simulation.
- Alerts avoid exposing sensitive content.

### US-E11-04 — Backup and reconstruction — P0

**Acceptance Criteria**

- Log and critical metadata are backed up.
- A projection is reconstructed in a test environment.
- Recovery objectives are documented and measured.

### US-E11-05 — Capacity management — P1

**Acceptance Criteria**

- Queue age, executor saturation and quotas are visible.
- The system applies backpressure rather than losing commands.
- Capacity planning decisions do not change governance priorities.

---

## Epic E12 — Governance of adapters, agents and contracts

**Objective:** to evolve the platform without losing compatibility or auditing.

### US-E12-01 — Version agent profiles — P1

**Acceptance Criteria**

- A published profile is immutable.
- A new version does not affect existing attempts.
- Capacities, restrictions and deprecation status are viewable.

### US-E12-02 — Contract tests of adapters — P1

**Acceptance Criteria**

- Each adapter passes a common sequence: start, status, events, cancel, result, errors and idempotence.
- Unsupported capabilities are declared.
- Proprietary statuses are mapped without loss of raw status.

### US-E12-03 — Govern the result schema — P0

**Acceptance Criteria**

- A versioned schema and valid/invalid examples are published before integration.
- Incompatible changes increment the version.
- The reading strategy for old versions is tested.

### US-E12-04 — Prepare the evolution of the input contract — P2

**Acceptance Criteria**

- Limitations of v1.0 are documented.
- A v2 proposal distinguishes contract, design revision, implementation base, approval, budgets and provenance.
- No migration alters historical v1.0 contracts.

## 5. Recommended scheduling

### Increment A — Observable Foundation

E1, E2, base E3, E7 and E11: catalog, contracts, events, projections, identity and observability. No real executor required; use controlled scenarios.

### Increment B — Supervised Dispatch

E4, E5 and E6: authorization, claim, a Factory adapter, life cycle and operational console.

### Increment C — Evidence and validation

E8, E9 and E10 complements: result contract, evidence, GitLab, reconciliation and independent validation.

### Increment D — Pilot hardening

Security tests, recovery, kill switch, load, exports, runbooks and MVP exit criteria.

## 6. Major Dependencies

```mermaid
flowchart LR
    E1[SDD Catalog] --> E2[Contracts]
    E2 --> E3[Authorization/Policy]
    E3 --> E4[Orchestration]
    E4 --> E5[Execution]
    E7[Events/Projections] --> E6[Console]
    E5 --> E8[Evidence/Validation]
    E8 --> E9[GitLab/Reconciliation]
    E3 --> E10[Security/Audit]
    E7 --> E11[Observability]
    E5 --> E12[Adapter governance]
```

The epics can be parallelized by slices, but no dispatch path must precede the P0 controls of contract, authorization, policy, claim, events and audit.

## 7. Cross-Cutting Definition of Done

A story is only finished if:

- nominal behavior and errors are tested;
- authorization and project isolation are tested;
- required events/audit are produced and validated;
- sensitive data is reviewed and redacted;
- necessary metrics, logs and traces exist;
- API documentation and domain model are up to date;
- compatibility and idempotence are checked;
- degraded and recovery modes are documented;
- UI accessibility criteria apply to Console stories;
- no fictitious evidence or endorsements are used to declare success.

## 8. Decisions to Resolve Before Development

1. Authority and approval lifecycle.
2. User/workload identity model and project boundaries.
3. Result contract v1 and relationship with GitLab artifacts.
4. Exact semantics of the claim and the conditions for completing dependencies.
5. Log strategy, projections and outbox.
6. Mandatory executor interface and capabilities.
7. Level of isolation required for the pilot then production.
8. Network policy, secrets, budgets and retention.
9. API style and real-time mechanism.
10. Initial deployment and recovery objectives.
11. Source of truth for agent profiles and policy bundles.
12. Independent validation process and duty conflicts.

These decisions must be materialized by ADR and evidence of feasibility. They should not be inferred from a technological example.
