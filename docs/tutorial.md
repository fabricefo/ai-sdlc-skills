# End-to-end SDD tutorial

This detailed tutorial demonstrates the original eleven-stage Agent Skill workflow for Specification-Driven Development (SDD), built around [GitHub Spec Kit](https://github.com/github/spec-kit). The goal is to turn a business idea into approved, traceable software delivery increments, with GitLab for work management and an external Software Factory for implementation.

The skills are generic; the running example is an enterprise AI platform. They are declarative instructions, not an executable orchestrator. Product and lot foundations, batch orchestration and delivery integration are methodological extensions, not native Spec Kit commands.

## 1. The Eleven Skills

| Skill | Level | Input | Main output |
|---|---|---|---|
| [product-foundation-generator](../skills/product-foundation-generator/SKILL.md) | Product | Business idea | Vision, constitution candidate, roadmap |
| [engineering-foundation-generator](../skills/engineering-foundation-generator/SKILL.md) | Engineering | Approved product foundation | Standards, global ADRs, delivery policies |
| [lot-foundation-generator](../skills/lot-foundation-generator/SKILL.md) | Lot | Roadmap increment | Requirements, architecture, feature inputs |
| [feature-sdd-specify](../skills/feature-sdd-specify/SKILL.md) | Feature | Feature inputs | Functional specs and checklists |
| [feature-sdd-plan](../skills/feature-sdd-plan/SKILL.md) | Feature | Approved specs and ADRs | Technical plans and contracts |
| [feature-sdd-tasks](../skills/feature-sdd-tasks/SKILL.md) | Feature | Approved plans | Tasks and work packages |
| [feature-sdd-analyze](../skills/feature-sdd-analyze/SKILL.md) | Quality | Specs, plans, tasks | Implementation readiness report |
| [sdd-gitlab-sync](../skills/sdd-gitlab-sync/SKILL.md) | Delivery | Approved work packages | Issues and verified mapping |
| [software-factory-handoff](../skills/software-factory-handoff/SKILL.md) | Delivery | Approved revision and issue mapping | Execution contracts |
| [feature-sdd-validate](../skills/feature-sdd-validate/SKILL.md) | Quality | Implementation and test evidence | Independent validation |
| [release-readiness](../skills/release-readiness/SKILL.md) | Release | Validated features and integrated candidate | Release recommendation |

```mermaid
flowchart TD
 P[Product Foundation] --> PA{Approve and ratify}
 PA --> E[Engineering Foundation]
 PA --> L[Lot Foundation]
 L --> LA{Approve lot scope}
 LA --> S[Specify]
 S --> SQ{Requirements ready?}
 SQ -->|Clarify| S
 SQ -->|Review passed| D[Plan]
 E --> EA{Approve standards and ADRs}
 EA --> D
 D --> T[Tasks]
 T --> A[Analyze]
 A --> Q{Implementation gate}
 Q -->|Corrections| D
 Q -->|Approved| G[GitLab dry run]
 G --> GA{Approve exact diff}
 GA --> H[Publish and prepare handoff]
 H --> HA{Authorize execution}
 HA --> F[External Software Factory]
 F --> V[Independent validation]
 V -->|Rework| F
 V --> R[Release readiness]
 R --> RA{Separate deployment approval}
```

## 2. Installation and prerequisites

Keep the generic library separate from the product repository. Install Spec Kit in the product repository using its official documentation and verify the installed commands, templates and scripts. Use an agent capable of reading/writing files and loading skills. GitLab API access and a Software Factory are needed only for the delivery phases; neither is bundled.

```bash
LIBRARY=/path/to/sdd-skills-complete
PROJECT=/path/to/product
mkdir -p "$PROJECT/.agents/skills"
# Inspect existing installations before copying; do not overwrite customizations.
for skill in "$LIBRARY"/skills/*/SKILL.md; do
  dir=$(dirname "$skill")
  target="$PROJECT/.agents/skills/$(basename "$dir")"
  if [ ! -e "$target" ]; then cp -R "$dir" "$target"; fi
done
```

Use `.agents/skills/` only if recognized by your agent; Claude Code generally uses `.claude/skills/`. Verify discovery of all eleven skills. Keep `docs/methodology/` and `schemas/` accessible, and pin the library revision for reproducibility. Do not copy example ADRs into an existing product without reconciling IDs and approval evidence.

For every tutorial prompt below, supply the following shared context (replace paths with real values):

```text
PRODUCT_ROOT: /path/to/product
METHODOLOGY_ROOT: /path/to/ai-sdlc-skills/docs/methodology
SCHEMA_ROOT: /path/to/ai-sdlc-skills/schemas
```

Run each prompt separately from the product root. Review actual artifacts and authorize the next phase explicitly. Placeholders in square brackets must be replaced with real evidence, not submitted as approvals. The example uses Lot 01; an optional Lot 00 can bootstrap the repository, CI and local environment using the same lifecycle.

## 3. Tutorial: Enterprise AI Platform

Run the following prompts in your agent from the root of the same repository. Prompts and deliverables are in English, in accordance with the skills' conventions. Proceed to the next step only after reviewing the files and resolving relevant blockers.

### Step 1 — Initialize the Product

Use `product-foundation-generator` in INIT mode (REVIEW if a product foundation already exists).

```text
Use the product-foundation-generator skill.
MODE: INIT
PRODUCT_NAME: Enterprise AI Platform
PRODUCT_DESCRIPTION:
Build an internal enterprise platform for governed access to LLMs and AI agents.
Deliver incrementally:
01 - Foundation: identity, groups, roles, model and agent catalogs, permissions, text chat, history and administration.
02 - MCP, Tools & Skills Management.
03 - Knowledge Management & Enterprise Connectors.
04 - Agent Builder & Deployment.
05 - Workflow Builder & Orchestration.
BUSINESS_CONSTRAINTS:
- Single enterprise; admission through a dedicated Entra ID group.
- Application-managed groups, customizable roles and group-only AI resource grants.
- Private owner-only conversations, configurable retention, fixed model per conversation.
- Target population: 100–1,000 users.
TECHNICAL_CONSTRAINTS:
- Azure, Entra ID, Angular, Spring Boot and PostgreSQL.
- LiteLLM is the exclusive LLM gateway; technical model configuration stays in LiteLLM.
- Application owns business catalog and desired access policy; synchronize with LiteLLM.
- Evaluate Spring AI and OpenTelemetry where justified; do not treat them as approved choices.
Generate the product foundation and candidate constitution. Keep unapproved decisions explicit. Stop before lot decomposition.
```

Expected outputs: `docs/product-vision.md`, `docs/product-roadmap.md`, `docs/domain-glossary.md`, overall architecture and security documentation, ADR register, `docs/speckit-inputs/constitution-input.md`, candidate constitution and report in `docs/product-foundation/`.

**Human Approval:** Review the vision, roadmap, constraints and open questions. Explicitly approve the constitution before ratification. Example of resuming the workflow, only after an actual review:

```text
Use the product-foundation-generator skill.
MODE: REVIEW
PRODUCT_NAME: Enterprise AI Platform
PRODUCT_DESCRIPTION: Continue the existing approved product foundation.
APPROVED_ANSWERS: [Insert actual approved decisions and exact candidate revision.]
Ratify only the explicitly approved constitution using the installed Spec Kit constitution workflow. Verify the resulting .specify/memory/constitution.md and report remaining blockers.
```

Do not submit this prompt with the placeholder unfilled. A candidate constitution is not a ratified constitution.

### Step 2 — Establish the Engineering Foundation

```text
Use the engineering-foundation-generator skill.
MODE: INIT
ADR_SEED: [Path to reviewed AI Platform ADR examples]
TECHNICAL_CONTEXT:
- Angular, Java/Spring Boot and PostgreSQL are preferred; verify supported versions.
- Azure and Entra ID; LiteLLM is the exclusive LLM gateway.
- Evaluate Spring AI, OpenTelemetry, modular monolith, BFF and SSE where justified.
- GitLab for work tracking and CI/CD; external Software Factory for execution.
Generate engineering standards, global ADRs, delivery policies and Definition of Done.
Reconcile existing ADR identifiers, distinguish accepted decisions from proposals,
and record blocking experiments. Do not generate code or pipelines.
Stop at engineering foundation review.
```

Outputs: `docs/engineering/`, `docs/delivery/`, `docs/adr/global/` and `docs/engineering/foundation-generation-report.md`. Review stack compatibility, module boundaries, security, testing, local development, CI/CD and execution restrictions. Use REVIEW mode with actual approved answers and explicit authorization to update affected documents. `ENGINEERING_READY` requires approval and no blocking gaps. The [25 example ADRs](../examples/ai-platform/docs/adr/global/README.md) are seeds, not blanket approval.

### Step 3 — Define the Foundation for Lot 01

```text
Use the lot-foundation-generator skill.
LOT_NUMBER: 01
LOT_NAME: Foundation
LOT_DESCRIPTION:
Provide enterprise SSO, user administration, application groups, customizable roles, model and agent catalogs, group-based AI permissions, reliable LiteLLM policy synchronization, streaming text chat, private conversation history, audit and integration status.
BUSINESS_CONSTRAINTS:
- Admission through the dedicated Entra ID group; default deny for AI resources.
- Administrators have no implicit access to AI resources or other users' conversations.
- One fixed model per conversation; configurable retention.
TECHNICAL_CONSTRAINTS:
- Reuse the approved product foundation and constitution.
- LiteLLM is the only inference gateway; validate gateway synchronization assumptions.
EXPLICIT_EXCLUSIONS:
Agent execution, MCP, tools, skills, RAG, attachments, multimodal chat, agent builder and workflow builder.
Generate the complete lot documentation and independent feature inputs. Do not execute speckit.specify.
```

Outputs: lot requirements and architecture, ADRs, inputs in `docs/speckit-inputs/lot-01/*.md`, and report `docs/specification-reports/lot-01/foundation-generation-report.md`.

**Human Approval:** Review coverage, vertical feature slices, dependencies, identifiers, proposed decisions and clarifications. The original project breakdown is shown below; a new generation may produce a different breakdown. Do not renumber existing features.

| ID | Feature |
|---|---|
| F001 | Authentication |
| F002 | User management |
| F003 | Groups and roles |
| F004 | Model catalog |
| F005 | Resource permissions |
| F006 | Gateway synchronization |
| F007 | Chat |
| F008 | History |
| F009 | Agent catalog |
| F010 | Audit and integration status |

### Step 4 — Generate the Lot Specifications

After approving the inventory, use `feature-sdd-specify` in LOT mode:

```text
Use the feature-sdd-specify skill.
MODE: LOT
LOT_NUMBER: 01
EXPECTED_SCOPE: F001–F010
EXPECTED_COUNT: 10
Generate all independent functional specifications using the installed GitHub Spec Kit workflow. Process in dependency order, generate requirements checklists and consolidated reports, and record unresolved clarifications. Stop before technical planning.
```

The EXPECTED_SCOPE and EXPECTED_COUNT assertions match the original inventory above; adapt them to the actual approved inventory or omit them. They are not quotas to meet.

Alternatively, specify only one feature without generating its dependencies:

```text
Use the feature-sdd-specify skill.
MODE: FEATURE
LOT_NUMBER: 01
FEATURE_ID: F001
Generate only the selected functional specification and requirements checklist. Review related features for consistency and update lot reports. Stop before technical planning.
```

To resume after clarification:

```text
Use the feature-sdd-specify skill.
MODE: FEATURE
LOT_NUMBER: 01
FEATURE_ID: F001
CLARIFICATION_ANSWERS: [Insert approved answers with clarification IDs.]
I authorize updating the existing F001 specification only to incorporate these approved answers. Update its checklist and the relevant lot reports. Reassess readiness; do not start planning.
```

In LOT mode, the same answers can be applied to affected features if the authorization to modify them explicitly covers those features. Approved specifications are preserved by default.

### Step 5 — Generate Technical Plans

```text
Use the feature-sdd-plan skill.
MODE: LOT
LOT_NUMBER: 01
Verify READY_FOR_PLAN and ENGINEERING_READY evidence.
Read global and lot ADRs, engineering standards, approved specs and checklists.
Generate technical plans using installed Spec Kit planning workflows.
Design shared identity, authorization, catalog and gateway boundaries consistently.
Record API contracts, data ownership, migrations, failure modes, security,
observability, test strategy and rollback. Propose missing ADRs without ratifying.
Report blocking experiments and cross-feature conflicts. Stop before tasks.
```

Outputs per feature: `plan.md`, `research.md`, `data-model.md`, `quickstart.md`, `contracts/` as applicable. Consolidated reports: `docs/planning-reports/lot-01/` with architecture consistency, shared components, technical dependencies, architecture decisions and planning report. Use FEATURE mode with `FEATURE_ID: F001` for a single plan. Review the design and approve applicable ADRs before proceeding; unverified blocking POCs prevent `READY_FOR_TASKS`.

### Step 6 — Generate Tasks and Work Packages

```text
Use the feature-sdd-tasks skill.
MODE: LOT
LOT_NUMBER: 01
Verify READY_FOR_TASKS for the approved scope.
Generate tasks using the installed Spec Kit workflow, including tests, security,
migrations, documentation and operational checks where applicable.
Use WORK_PACKAGE granularity. Preserve feature-qualified task IDs, map each task
exactly once, identify dependencies and safe parallelism, validate the JSON schema
and semantic coverage. Do not publish issues or implement code.
```

Outputs: per-feature `tasks.md`, `docs/delivery/lot-01/work-packages.json`, and `docs/task-reports/lot-01/` containing dependency graph, execution order, parallelization plan, shared tasks and task generation report. Review independent testability, ownership and dependency cycles before accepting `READY_FOR_ANALYZE`.

### Step 7 — Analyze Before Implementation

```text
Use the feature-sdd-analyze skill.
MODE: LOT
LOT_NUMBER: 01
Verify current READY_FOR_ANALYZE evidence.
Run the installed Spec Kit analysis or documented equivalent in read-only mode.
Trace every requirement and acceptance scenario to design, task and planned test.
Check constitution, ADRs, security, privacy, migrations, shared contracts and
work package schema/dependencies. Classify findings and identify owners.
Do not modify analyzed artifacts. Report implementation readiness.
```

Outputs: `docs/analysis-reports/lot-01/` with requirements coverage, constitution compliance, cross-feature consistency, findings and implementation readiness. Return corrections to the owning skill; rerun affected gates after changes. `READY_FOR_IMPLEMENT` is a recommendation, not permission to publish or execute.

### Step 8 — Synchronize GitLab Issues

```text
Use the sdd-gitlab-sync skill.
MODE: LOT
LOT_NUMBER: 01
OPERATION: DRY_RUN
GITLAB_TARGET: [Actual host and project ID]
APPROVED_REVISION: [Actual approved commit SHA]
Verify approved analysis and package records. Discover GitLab capabilities.
Show exact creates, updates and dependency links, managed fields and diff digest.
Preserve human-owned fields. Do not write to GitLab.
```

Review the diff, target and permissions. Only after explicit authorization run:

```text
Use the sdd-gitlab-sync skill.
MODE: LOT
LOT_NUMBER: 01
OPERATION: PUBLISH
GITLAB_TARGET: [Reviewed host and project ID]
APPROVAL: [Actual approval of current diff digest and target]
Recheck remote state and approved revision. Publish only authorized changes.
Persist verified mappings and report partial failures. Do not trigger execution.
```

Outputs: `docs/delivery/lot-01/issue-mapping.json` and `synchronization-report.md`. `RECONCILE` updates approved managed fields using a new reviewed diff; `STATUS` and `AUDIT` are read-only. Missing API access blocks publication; a local diff is not proof of `PUBLISHED`.

### Step 9 — Prepare Software Factory Handoff

```text
Use the software-factory-handoff skill.
MODE: FEATURE
LOT_NUMBER: 01
FEATURE_ID: F001
APPROVED_REVISION: [Full approved commit SHA]
EXECUTION_APPROVAL: [Actual scope- and revision-bound approval reference]
EXECUTION_LIMITS: [Approved timeout and maximum attempts]
Verify published issue mapping, analysis, accepted ADRs and execution policies.
Generate one schema-valid contract per selected work package, pin every artifact
path to the approved revision and record dependencies and expected evidence.
Verify factory access to the revision. Do not dispatch work or modify code.
```

Outputs: `docs/delivery/lot-01/execution-contracts/<work-package-id>.json` and `handoff-report.md`. Review contract digest, execution scope, isolation, credentials, cost/network restrictions and quality gates. `READY_FOR_EXECUTION` requires actual approval; dispatch is a separate authorized operation. Use LOT mode only when the complete selected scope is approved.

### Step 10 — Execute in the External Software Factory

This is not a bundled skill. Integrate the chosen factory with GitLab and the execution-contract schema. Submit approved contracts through its supported interface only after dispatch authorization. The factory must verify dependencies, use isolated workspaces, honor bounded attempts and produce a merge request, implementation commit and actual test evidence. No direct merge, production deployment or unapproved architecture changes. Failed attempts retain evidence; changed scope returns to design review.

```mermaid
sequenceDiagram
 participant G as GitLab
 participant F as Software Factory
 participant A as Coding agent
 participant C as CI
 participant V as Independent validator
 F->>G: Resolve approved package and dependencies
 F->>A: Assign pinned contract in isolation
 A->>G: Submit merge request
 G->>C: Run pipeline
 C-->>F: Revision-bound results
 F->>V: Submit MR and evidence
 V-->>G: Validation outcome
```

### Step 11 — Validate the Implementation Independently

```text
Use the feature-sdd-validate skill.
MODE: FEATURE
LOT_NUMBER: 01
FEATURE_ID: F001
EVIDENCE: [Actual contract, MR, implementation SHA, pipeline and test artifacts]
Verify READY_FOR_VALIDATION evidence and inspect the implementation diff.
Independently verify every acceptance scenario, including denied admission,
concurrent JIT provisioning, logout and absence of implicit AI access where specified.
Run authorized isolated tests or retrieve trustworthy CI evidence. Record commands,
exit codes, revision and coverage. Do not change code, tests or requirements.
```

Outputs: `docs/validation-reports/lot-01/F001/` with acceptance report, test evidence, requirements coverage, security validation, architecture compliance and validation report. Missing mandatory evidence is BLOCKED; failures require rework. A green pipeline alone is insufficient. Prefer a separate reviewer context and disclose if the implementing agent also validates. Repeat for all required features or use LOT mode with integration summary.

### Step 12 — Assess Release Readiness

```text
Use the release-readiness skill.
MODE: LOT
LOT_NUMBER: 01
RELEASE_CANDIDATE: [Actual candidate SHA and deployment target]
EVIDENCE: [Validated features, integrated tests, security and operational approvals]
Verify all required features at the candidate revision or prove unchanged scope
and rerun affected checks. Review migrations, rollback/restore, capacity, monitoring,
retention, support ownership, runbooks and release notes.
Recommend GO, CONDITIONAL_GO or NO_GO with evidence and residual risks.
Do not deploy, merge or tag.
```

Outputs: `docs/release-reports/lot-01/` with release report, acceptance matrix, operational checklist, rollback review and release notes. CONDITIONAL_GO remains non-ready until conditions are verified. Deployment requires separate authorization.

## 4. Documentation Chain and Traceability

```mermaid
flowchart LR
 O[Business objectives] --> L[Lot requirements] --> I[Feature inputs] --> S[Spec and acceptance criteria] --> P[Plan] --> T[Tasks] --> W[Work packages] --> G[GitLab issues] --> C[Execution contract] --> M[MR and commit] --> V[Test evidence] --> R[Release decision]
 K[Constitution and accepted ADRs] -. constrain .-> P
 K -. constrain .-> V
```

Illustrative product repository (actual Spec Kit paths and slugs may differ):

```text
project/
├── .specify/memory/constitution.md
├── docs/
│   ├── product-vision.md
│   ├── product-roadmap.md
│   ├── domain-glossary.md
│   ├── product-foundation/
│   ├── architecture/
│   ├── adr/
│   │   ├── decisions.md
│   │   ├── global/
│   │   └── lots/
│   ├── engineering/
│   ├── requirements/lot-01-mvp.md
│   ├── speckit-inputs/lot-01/001-authentication.md
│   ├── specification-reports/lot-01/
│   │   ├── foundation-generation-report.md
│   │   ├── index.md
│   │   ├── dependency-matrix.md
│   │   ├── requirements-traceability.md
│   │   ├── clarification-register.md
│   │   ├── consistency-report.md
│   │   └── generation-report.md
│   ├── planning-reports/lot-01/
│   ├── task-reports/lot-01/
│   ├── analysis-reports/lot-01/
│   ├── delivery/lot-01/
│   │   ├── work-packages.json
│   │   ├── issue-mapping.json
│   │   ├── synchronization-report.md
│   │   ├── execution-contracts/
│   │   └── handoff-report.md
│   ├── validation-reports/lot-01/F001/
│   └── release-reports/lot-01/
└── specs/001-authentication/
    ├── spec.md
    ├── checklists/requirements.md
    ├── plan.md
    ├── research.md
    ├── data-model.md
    ├── quickstart.md
    ├── contracts/
    └── tasks.md
```

Keep stable feature IDs separate from generated directory numbers. Preserve legacy ADR registers. See [artifact contracts](methodology/artifact-contracts.md) and [traceability model](methodology/traceability-model.md).

## 5. ADR Governance

The constitution defines non-negotiable principles. Accepted global ADRs define cross-cutting decisions; lot ADRs refine them without silently overriding them. Engineering standards translate decisions into implementation conventions. Plans apply the decisions to individual features.

```mermaid
flowchart TD
 A[Accepted global and lot ADRs] --> P[Feature plan]
 P --> Q{Missing or conflicting decision?}
 Q -->|Yes| D[Proposed ADR or arbitration]
 D --> H{Human review}
 H -->|Approved decision| P
 Q -->|No| R[Plan compliance review]
```

Record ADR ID, scope, status, applicability, rationale and plan evidence. PROPOSED and EXPERIMENT_REQUIRED decisions are not accepted constraints. Resolve blocking decisions before planning readiness. Never renumber or silently supersede accepted decisions. See [ADR governance](methodology/adr-governance.md) and [AI Platform ADR index](../examples/ai-platform/docs/adr/global/README.md).

## 6. GitLab and Software Factory Integration

| Information | Authoritative source |
|---|---|
| Requirements | Approved spec.md |
| Design | Approved plan.md and ADRs |
| Task decomposition | tasks.md |
| Work grouping | work-packages.json |
| Issue identity | Verified issue-mapping.json |
| Assignment and operational status | GitLab |
| Implementation | Git commit and MR |
| Test evidence | Actual CI artifacts |
| Acceptance | Independent validation report |

Map lots to milestones, features to parent issues where supported, and work packages to issues. Fall back to ordinary issues and explicit dependency metadata when GitLab edition/version lacks hierarchy. Stable markers prevent duplicate creation; ambiguous timeouts require lookup before retry. Never automatically delete or close issues or overwrite human assignments/comments/status. GitLab edits do not silently change approved specs.

Machine-readable contracts: [work package schema](../schemas/work-package.schema.json), [issue mapping schema](../schemas/issue-mapping.schema.json), [execution contract schema](../schemas/execution-contract.schema.json). See [example contracts](../examples/contracts/README.md). Schema validation is necessary but not sufficient: verify unique IDs, acyclic dependencies, approvals, exact revisions and tracked paths. No secrets in artifacts. A factory must enforce the execution policy independently of the contract generator.

## 7. Quality Gates and Recovery

| Gate | Required evidence | Successful state |
|---|---|---|
| Product | Approved scope, roadmap, ratified constitution | APPROVED |
| Engineering | Approved applicable standards and ADRs, no blocking gaps | ENGINEERING_READY |
| Lot | Approved boundaries, inputs and dependency graph | READY_FOR_SPECIFY |
| Specify | Testable requirements, checklist, critical clarifications resolved | READY_FOR_PLAN |
| Plan | Design artifacts, accepted applicable ADRs, feasibility evidence | READY_FOR_TASKS |
| Tasks | Requirement coverage, stable IDs, acyclic dependencies | READY_FOR_ANALYZE |
| Analyze | No blocking inconsistencies or constitution violations | READY_FOR_IMPLEMENT |
| Publish | Authorized dry-run diff, verified issue mapping | PUBLISHED |
| Handoff | Approved immutable revision, valid contract, dependencies identified | READY_FOR_EXECUTION |
| Execute | MR and actual build/test evidence for exact revision | READY_FOR_VALIDATION |
| Validate | Independent acceptance and security evidence | VALIDATED |
| Release | Integrated tests, migrations, rollback, operational approval | READY_FOR_RELEASE |

Readiness is not authorization. Record scope, input revision or digest, evidence, reviewer, timestamp, findings and outcome. Changed inputs invalidate affected downstream gates. Missing evidence is BLOCKED, not PASS.

```mermaid
stateDiagram-v2
 [*] --> GENERATED
 GENERATED --> NEEDS_CLARIFICATION: Critical question
 GENERATED --> BLOCKED: Missing evidence
 GENERATED --> READY_FOR_NEXT_PHASE: Checks passed
 NEEDS_CLARIFICATION --> GENERATED: Approved answers
 BLOCKED --> GENERATED: Blocker resolved
 READY_FOR_NEXT_PHASE --> GENERATED: Input changed
 READY_FOR_NEXT_PHASE --> [*]: Separate approval
```

The diagram is conceptual; use actual phase-specific statuses from [status model](methodology/status-model.md). Track feature readiness, package publication, execution attempts and lot release separately. ALREADY_EXISTS is not evidence of readiness. For partial batch failures, continue independent eligible features and preserve unrelated report entries. Do not start downstream work for blocked features.

## 8. Common Rules and Limitations

- Preserve approved artifacts and local changes; no destructive Git, commits, pushes, merges or deployment without explicit authorization.
- Use installed Spec Kit workflows where available; document equivalent fallback and limitations. Slash commands are not necessarily shell commands.
- Verify actual branches and paths; never assume batch outputs share a working tree.
- Separate proposals, evidence, approval and execution. Do not invent tests, approvals, versions or security decisions.
- Keep secrets out of documents and issues. Use least privilege for GitLab and isolated factory execution.
- Use LOT mode for coherent design and FEATURE mode for targeted work; release is LOT only. Publication and execution authorization must match exact scope.
- The library is declarative. It does not include an executable GitLab client, Software Factory runtime or automatic deployment. The tutorial is illustrative, not an executed integration test.

## 9. Individual Skill Documentation

- [product-foundation-generator](../skills/product-foundation-generator/README.md) — installation and usage.
- [engineering-foundation-generator](../skills/engineering-foundation-generator/README.md) — installation and usage.
- [lot-foundation-generator](../skills/lot-foundation-generator/README.md) — installation and usage.
- [feature-sdd-specify](../skills/feature-sdd-specify/README.md) — installation and usage.
- [feature-sdd-plan](../skills/feature-sdd-plan/README.md) — installation and usage.
- [feature-sdd-tasks](../skills/feature-sdd-tasks/README.md) — installation and usage.
- [feature-sdd-analyze](../skills/feature-sdd-analyze/README.md) — installation and usage.
- [sdd-gitlab-sync](../skills/sdd-gitlab-sync/README.md) — installation and usage.
- [software-factory-handoff](../skills/software-factory-handoff/README.md) — installation and usage.
- [feature-sdd-validate](../skills/feature-sdd-validate/README.md) — installation and usage.
- [release-readiness](../skills/release-readiness/README.md) — installation and usage.

## 10. Shared Methodology

- [Adr Governance](methodology/adr-governance.md)
- [Artifact Contracts](methodology/artifact-contracts.md)
- [Gitlab Integration](methodology/gitlab-integration.md)
- [Quality Gates](methodology/quality-gates.md)
- [Sdd Lifecycle](methodology/sdd-lifecycle.md)
- [Software Factory Integration](methodology/software-factory-integration.md)
- [Status Model](methodology/status-model.md)
- [Traceability Model](methodology/traceability-model.md)

**Recommended adoption:** pilot the engineering foundation and F001 Authentication on a sandbox repository. Verify real Spec Kit commands, GitLab permissions, factory contract enforcement and independent test evidence before scaling to the full lot. Review the methodology after the pilot rather than adding untested automation.
## Next steps

- [Skills catalogue](skills-catalog.md)
- [Software Factory architecture](software-factory/README.md)
- [Repository home](../README.md)
