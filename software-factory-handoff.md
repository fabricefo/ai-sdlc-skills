# Software Factory Handoff

## Bridging Specification-Driven Development and Agentic Software Engineering

*An architecture pattern for governed, traceable and technology-independent software delivery.*

When AI coding agents become part of a software delivery organization, the challenge is no longer simply generating code. It is ensuring that the right work is executed against the right requirements, under the right constraints, with evidence that the result satisfies the original intent.

Specification-Driven Development (SDD) provides a structured way to express that intent. GitLab provides a place to manage work, code reviews and delivery pipelines. An agentic Software Factory can execute implementation work. But these three systems need a reliable boundary between design and execution.

This article proposes **Software Factory Handoff**: a contract-based architecture pattern that transforms approved design artifacts into bounded, revision-pinned units of executable work.

The central idea is simple: **an issue describes work; an execution contract defines the conditions under which that work may be performed.**

> This article describes a proposed reference architecture and a declarative SDD skill with a version 1.0 JSON contract. It is not a report of a production deployment or a claim that the integrations have already been implemented.

## 1. Separating design from execution

A useful division of responsibilities is to treat SDD as the design authority, GitLab as the work-management system, the Software Factory as the execution authority, and independent validation as the quality authority.

| Component | Responsibility |
|---|---|
| SDD / [GitHub Spec Kit](https://github.com/github/spec-kit) | Requirements, technical design, implementation tasks and consistency analysis |
| Architecture Decision Records (ADRs) | Approved architectural decisions and their rationale |
| GitLab | Issues, assignments, operational status, merge requests and CI/CD |
| Software Factory Handoff | Resolve approved context, verify scope and prepare execution contracts |
| Software Factory | Schedule and execute work in controlled environments |
| Independent validation | Verify implementation against requirements and actual evidence |

```mermaid
flowchart TD
    subgraph Design[Design time]
        S[Functional specification] --> P[Technical plan]
        ADR[Accepted ADRs and engineering standards] --> P
        P --> T[Tasks and work packages]
        T --> A[Consistency analysis]
        A --> G{Approved for implementation?}
        G -->|Corrections| P
    end
    G -->|Yes| GL[GitLab issue synchronization]
    GL --> H[Software Factory Handoff]
    H --> C[Revision-pinned execution contract]
    C --> Q{Dispatch authorized?}
    Q -->|Yes| F[External Software Factory]
    F --> MR[Merge request and CI evidence]
    MR --> V[Independent validation]
    V --> R[Release readiness]
```

This separation makes it possible to replace the execution platform without redesigning the upstream specification workflow, provided the replacement implements the contract and its enforcement semantics. It also avoids making a particular coding agent the owner of architectural decisions.

The handoff is a methodological extension around Spec Kit, not a native Spec Kit command.

## 2. Why a GitLab issue is not enough

Consider an issue titled **Implement enterprise authentication with Microsoft Entra ID**. A human engineer can consult the specification, find relevant ADRs, ask an architect about ambiguities and understand the organization's delivery policies. An autonomous agent needs those boundaries to be explicit.

| Risk | Handoff response |
|---|---|
| Incomplete functional context | Reference the approved specification and acceptance criteria |
| Inconsistent architecture | Identify applicable accepted ADRs and engineering standards |
| Stale documentation | Pin source artifacts to an exact Git revision |
| Scope expansion | Identify authorized task IDs |
| Incorrect execution order | Declare work-package dependencies |
| Excessive resource consumption | Require bounded attempts, time and policy-defined budgets |
| Unauthorized changes | Apply explicit execution restrictions |
| Unverifiable results | Define expected outputs and quality gates |
| Malicious instructions in issue or repository text | Enforce authorization and policy outside the agent's prompt |

GitLab remains valuable as an operational interface. The execution contract complements it; it does not duplicate the issue tracker or replace the source specification.

## 3. Five distinct delivery objects

A contract-based workflow distinguishes five objects that are often conflated.

| Object | Purpose | Source of truth |
|---|---|---|
| Task | Elementary implementation action | `tasks.md` |
| Work package | Coherent, independently deliverable group of tasks | `work-packages.json` |
| Issue | Operational tracking and assignment | GitLab |
| Execution contract | Approved context, scope and execution conditions | Handoff artifact |
| Execution run | One actual attempt to perform the work | Software Factory execution state |

```mermaid
flowchart TD
    T1[T001: Create identity domain model] --> WP[F001-WP001: Identity domain and persistence]
    T2[T002: Implement user persistence] --> WP
    WP --> I[GitLab issue: tracking and assignment]
    WP --> C[Execution contract: context and constraints]
    I --> C
    C --> R1[Execution run 1]
    C --> R2[Authorized retry if needed]
```

A work package is generally a better scheduling unit than a single fine-grained task. It should have a coherent outcome, clear dependencies, testable acceptance conditions and a manageable change surface. A single work package may require multiple execution attempts; an attempt must not silently expand the original authorization.

## 4. Anatomy of an execution contract

The current reference contract uses JSON and a JSON Schema (Draft 2020-12). The following example illustrates an authentication work package for an enterprise AI platform. The all-zero revision and approval reference are deliberately non-operational placeholders. The timeout and retry limit are illustrative, not recommended defaults or actual authorizations.

```json
{
  "schema_version": "1.0",
  "work_package_id": "F001-WP001",
  "repository": "example/ai-platform",
  "revision": "0000000000000000000000000000000000000000",
  "artifact_paths": [
    ".specify/memory/constitution.md",
    "specs/001-authentication/spec.md",
    "specs/001-authentication/plan.md",
    "specs/001-authentication/tasks.md",
    "docs/engineering/engineering-standards.md",
    "docs/delivery/agent-execution-policy.md"
  ],
  "task_ids": ["T001", "T002"],
  "adr_ids": ["ADR-0001", "ADR-0002", "ADR-0009"],
  "depends_on": [],
  "approval_ref": "EXAMPLE-NOT-APPROVED",
  "execution": {
    "isolated_workspace": true,
    "allow_direct_merge": false,
    "allow_production_deployment": false,
    "allow_architecture_changes": false,
    "max_attempts": 2,
    "timeout_minutes": 30
  },
  "quality_gates": ["build", "unit-tests", "integration-tests", "static-analysis"],
  "expected_outputs": ["merge-request", "implementation-commit", "test-evidence", "task-coverage"]
}
```

| Field | Meaning |
|---|---|
| `schema_version` | Version of the exchange format |
| `work_package_id` | Stable identity of the work package |
| `repository`, `revision` | Repository identity and exact approved Git commit |
| `artifact_paths` | Tracked files containing the approved context |
| `task_ids` | Authorized task scope |
| `adr_ids` | Applicable architectural decisions |
| `depends_on` | Prerequisite work packages |
| `approval_ref` | Reference to independently verifiable approval |
| `execution` | Isolation, restrictions and execution limits |
| `quality_gates` | Required checks |
| `expected_outputs` | Deliverables and evidence to return |

Network, credential and cost restrictions are currently expressed in the referenced execution policy rather than as first-class JSON fields. The ADR IDs must be resolved to their actual documents at the pinned revision; the example is not an exhaustive context inventory.

JSON Schema validation checks structure, not truth. A syntactically valid commit may not exist, an approval reference may be fabricated, and a policy flag may not be enforced. Semantic validation and runtime controls are indispensable.

## 5. Revision pinning and approval freshness

A mutable branch name is not an adequate reference for approved requirements. If an agent reads the latest branch contents, it may implement a specification that changed after review.

```mermaid
flowchart LR
    A[Commit A: initial specification] --> B[Commit B: approved design]
    B --> C[Commit C: ADR change]
    C --> D[Commit D: specification change]
    B --> E[Execution contract pinned to B]
    C -.-> F[Reassess affected approvals]
    D -.-> F
    F -.-> E
```

Pinning preserves the identity of the approved inputs. It does not grant perpetual permission to execute them. An applicable change in requirements, ADRs or policy must trigger reassessment of downstream readiness. Revoked or stale approval blocks dispatch.

There is also a distinction between the **design revision** and the **implementation base revision**. A dependent work package may need code merged by an earlier package while still using the same approved design. Version 1.0 contains one revision field; a future contract should distinguish these revisions and verify their compatibility. Until then, the integration must explicitly resolve the code base and block ambiguous or incompatible execution rather than silently using the latest branch.

## 6. The handoff workflow

The declarative `software-factory-handoff` skill prepares contracts without implementing code or dispatching work. It supports a single feature or an entire lot (delivery increment).

1. **Discover:** inventory the requested features, work packages and verified GitLab issue mapping.
2. **Check readiness:** inspect the upstream analysis and approval evidence; reject stale gates.
3. **Resolve context:** locate the constitution, specification, plan, tasks, accepted ADRs and engineering policies.
4. **Verify authorization:** bind approval to the actual scope and full Git revision; verify execution limits and dependency references.
5. **Generate:** write one contract per eligible work package.
6. **Validate:** check the JSON Schema and semantic consistency with the package, issue mapping and tracked files at the approved revision. Reject path traversal and unresolved references.
7. **Report:** record contract digests, approval evidence, output paths, dependencies and blockers.

The skill requires the upstream `PUBLISHED` gate. Its successful output is `READY_FOR_EXECUTION`, which indicates readiness, not permission to dispatch. A package with pending dependencies can have a prepared contract, but cannot be scheduled until those dependencies satisfy their completion conditions.

Illustrative repository layout:

```text
docs/delivery/lot-01/
├── work-packages.json           # Task generation
├── issue-mapping.json           # GitLab synchronization
├── synchronization-report.md    # GitLab synchronization
├── execution-contracts/         # Handoff
│   ├── F001-WP001.json
│   └── F001-WP002.json
└── handoff-report.md             # Handoff
```

The handoff must preserve approved upstream artifacts. It should never invent missing approvals, test results or execution limits.

## 7. Execution in the Software Factory

Once separately authorized, the Factory consumes the contract and creates an isolated execution run. Its orchestrator verifies the contract, checks dependency completion, resolves the approved context and assigns the work to an appropriate agent.

```mermaid
sequenceDiagram
    participant H as Handoff
    participant G as GitLab
    participant D as Authorized Dispatcher
    participant F as Software Factory
    participant A as Coding Agent
    participant C as CI/CD
    participant V as Independent Validation
    H->>G: Verify issue mapping
    H->>H: Prepare and validate contract
    H-->>D: Ready contract and evidence
    D->>F: Submit after dispatch authorization
    F->>F: Verify approval, revision and policy
    F->>G: Verify dependencies
    F->>A: Start isolated execution
    A->>A: Read approved context and implement scope
    A->>G: Create merge request
    G->>C: Run pipeline
    C-->>F: Return test evidence
    alt Checks fail and retry is authorized
        F->>A: Bounded remediation
    else Checks pass
        F-->>V: MR, commit and evidence
        V-->>G: Validation outcome
    end
```

The Factory should return the merge request, implementation commit, CI pipeline reference, test evidence, task coverage and any deviations. Failed or exhausted runs must be reported rather than presented as completed work. Independent validation must verify that the evidence belongs to the exact implementation revision and covers the approved requirements; a green pipeline alone is insufficient.

Direct merge and production deployment are prohibited by the current contract. They require separate governance and authorization.

## 8. Dependency-aware parallelism

Work packages can expose opportunities for parallel implementation without making parallelism an unconditional promise.

```mermaid
flowchart TD
    W1[WP001: Identity domain] --> W2[WP002: Backend OIDC]
    W1 --> W3[WP003: Frontend login]
    W2 --> W4[WP004: End-to-end tests]
    W3 --> W4
```

In this illustrative authentication feature, backend and frontend work may run concurrently after the identity foundation is available, provided their interfaces are agreed and their change surfaces are compatible. End-to-end tests depend on both.

The handoff declares dependencies; the Factory owns actual scheduling, concurrency limits, workspace isolation, conflict detection and integration. It must detect dependency cycles and avoid scheduling the same authorized work twice. An issue marked closed is not sufficient proof that a dependency has been integrated and validated to the required level.

## 9. Integrating GitLab and the Software Factory

Three integration styles are reasonable candidates. The choice depends on the Factory's capabilities and the GitLab deployment.

| Pattern | Mechanism | Trade-off |
|---|---|---|
| Pull-based | Factory polls for eligible issues and retrieves contracts | Simple pilot; requires polling, durable claims and reconciliation |
| Event-driven | GitLab events notify a durable queue or dispatcher | Responsive and decoupled; requires deduplication and recovery |
| Direct API | Authorized dispatcher submits contracts to the Factory API | Straightforward when an API exists; requires retry and status reconciliation |

```mermaid
flowchart LR
    G[GitLab] -->|Eligible work| P[Pull adapter]
    G -->|Events| Q[Durable queue]
    D[Authorized dispatcher] -->|API submission| F[Software Factory]
    P --> F
    Q --> F
    F -->|Status and evidence| G
```

For an initial proof of concept, a pull-based adapter is a pragmatic option. Event-driven delivery may be preferable as scale and latency requirements grow. Neither pattern removes the need to verify authorization, acquire an atomic work claim and reconcile failures. A webhook or issue label is a notification, not an authorization credential.

The GitLab version, edition, authentication mechanism and Factory API remain implementation decisions. No live integration is assumed here.

## 10. Security and governance at the boundary

The contract is useful only if its restrictions are enforced outside the coding agent. Repository files, issue descriptions and generated prompts are untrusted inputs; they must not be able to override the execution policy.

A production implementation should enforce least-privilege credentials, isolated workspaces, restricted network access, secret handling, time and cost limits, bounded retries and auditable execution. Branch protections and merge-request approvals should prevent an agent from bypassing review. Scope drift or a new architectural decision should stop the affected work and return it to the design authority.

An approval reference must be checked against a trusted authority, including its scope, revision, validity and revocation status. A contract digest can detect changes but does not establish authenticity on its own. The Factory must verify both integrity and authorization before execution.

## 11. From an Agent Skill to deterministic delivery tooling

A declarative skill is a useful starting point for experimentation. It can identify relevant context, explain inconsistencies and prepare a human-readable report. It should not be the sole enforcement mechanism for security-sensitive decisions.

| Responsibility | Suitable implementation |
|---|---|
| Context discovery and explanation | Agent-assisted, with review |
| Git revision and tracked-file resolution | Deterministic tooling |
| Schema and semantic validation | Deterministic tooling |
| Approval and revocation checks | Trusted authorization service or policy verifier |
| Dependency resolution and work claims | Deterministic scheduler |
| Dispatch and status reconciliation | API adapters with persistent state |
| Functional acceptance | Independent validation with actual evidence |

A possible future toolkit could expose a CLI and reusable adapters:

```text
sdd-delivery-toolkit/
├── gitlab-adapter/
├── work-package-resolver/
├── contract-generator/
├── contract-validator/
├── approval-verifier/
├── dependency-resolver/
├── factory-adapters/
└── cli/
```

Illustrative interface (not implemented commands):

```bash
sdd delivery sync --lot 01 --dry-run
sdd handoff generate --feature F001
sdd handoff validate --lot 01
sdd factory dispatch --work-package F001-WP001
sdd factory status --lot 01
```

The dispatch command would still require an independently verified authorization. The goal is to make the workflow reproducible and auditable while keeping the reasoning capabilities of agents where they add value.

## 12. Practical example: preparing a handoff

The following prompt illustrates the declarative skill workflow. It assumes approved specifications, plans, tasks, analysis and published GitLab issues already exist. Replace all bracketed values with actual approved evidence.

```text
Use the software-factory-handoff skill.

MODE: FEATURE
LOT_NUMBER: 01
FEATURE_ID: F001
PRODUCT_ROOT: Current product repository.
METHODOLOGY_ROOT: Path to the shared SDD methodology.
APPROVED_REVISION: [Actual approved commit SHA]
EXECUTION_APPROVAL: [Actual scope- and revision-bound approval reference]
EXECUTION_LIMITS: [Approved timeout and maximum attempts]

Prepare one execution contract per approved work package.
Verify upstream readiness and the published GitLab issue mapping.
Resolve applicable specifications, plans, tasks, ADRs and policies.
Pin source artifacts to the approved revision.
Verify dependencies and execution authorization.
Validate each contract against execution-contract.schema.json.
Generate the handoff report and identify blockers.
Do not implement, dispatch, merge or deploy.
Stop at READY_FOR_EXECUTION.
```

A lot-wide invocation can prepare multiple contracts in dependency order, while preserving blocked items and unrelated report entries. It does not authorize a batch execution.

## 13. Evolving the contract for production use

The version 1.0 input schema is a foundation, not a complete production protocol. The following extensions are proposed rather than implemented.

| Area | Current approach | Proposed evolution |
|---|---|---|
| Contract identity | Schema version and package ID | Unique contract ID and immutable contract revision |
| Integrity | Git revision and digest in report | Verifiable artifact digests and authenticated contract provenance |
| Approval | Reference | Verifiable, scoped, expiring and revocable authorization |
| GitLab | External issue mapping | Explicit project and issue identity |
| Execution base | Single revision | Separate design and implementation base revisions |
| Budget | Referenced policy | Structured enforceable resource limits |
| Dependencies | Package IDs | Required revisions and completion evidence |
| Idempotency | Factory responsibility | Dispatch identity, atomic claims and replay protection |
| Results | Expected output names | Versioned execution-result schema |

The most important next step is a complementary **execution result contract**. It should identify the input contract and execution run, the actual code revision, the merge request, pipeline and test evidence, task coverage, deviations and terminal outcome. Independent validation should remain responsible for acceptance rather than treating a Factory success status as proof of compliance.

```mermaid
flowchart TD
    S[SDD: design authority] --> C[Execution contract]
    G[GitLab: work management] --> C
    C --> F[Software Factory: execution authority]
    F --> R[Execution result contract - proposed]
    R --> V[Independent validation: quality authority]
    V --> L[Release readiness]
```

Together, these two contracts would provide a stable input/output boundary for multiple execution platforms, including specialized frontend, backend, infrastructure or testing agents.

## 14. Conclusion

Agentic software engineering needs more than a backlog and a powerful coding model. It needs an explicit relationship between intent, authority, execution and evidence.

Software Factory Handoff provides that relationship by turning approved SDD artifacts into bounded execution contracts. GitLab remains the operational work-management system, the Factory remains replaceable, and independent validation retains authority over acceptance.

The pattern can start as a lightweight declarative skill and evolve into deterministic delivery tooling. Its value lies not in adding another document for its own sake, but in making the design-to-execution boundary explicit, enforceable and traceable.

**Specify the intent. Approve the design. Contract the execution. Verify the evidence.**
