# SDD Skills — From Product Vision to Functional Specifications

A library of three complementary Agent Skills for structuring software projects using **Specification-Driven Development (SDD)**, built around [GitHub Spec Kit](https://github.com/github/spec-kit).

The goal is to turn a business idea into independent, traceable functional specifications ready for technical planning, with human approval between levels. The skills are generic; the example below uses an enterprise AI platform.

## 1. The Three Skills

| Skill | Level | Input | Main Output |
|---|---|---|---|
| [product-foundation-generator](product-foundation-generator/SKILL.md) | Product | Initial vision, constraints, objectives | Vision, candidate constitution, roadmap, overall architecture |
| [lot-foundation-generator](lot-foundation-generator/SKILL.md) | Lot | Description of a roadmap lot (delivery increment) | Lot requirements, logical architecture, ADRs, feature inputs |
| [feature-sdd-specify](feature-sdd-specify/SKILL.md) (v2.0) | Feature | Inputs for a lot or a feature | `spec.md`, checklists, clarifications and reports |

Each skill is declarative: `SKILL.md` contains the instructions and `references/` contains detailed resources. No additional scripts are bundled.

```mermaid
flowchart TD
    A[Product Idea] --> P[Product Foundation Generator]
    P --> V[Vision · Candidate Constitution · Roadmap]
    V --> G{Human Approval}
    G -->|Revisions| P
    G -->|Approval and Ratification| L[Lot Foundation Generator]
    L --> I[Requirements · ADRs · Feature Inputs]
    I --> H{Lot Approval}
    H -->|Revisions| L
    H -->|Scope Approved| S[Feature SDD Specify]
    S --> F[Specs · Checklists · Reports]
    F --> Q{Requirements Sufficiently Complete?}
    Q -->|Clarifications| S
    Q -->|READY_FOR_PLAN and Human Review| T[Technical Planning]
    T -.-> U[Tasks · Implementation · Validation]
    classDef future stroke-dasharray: 5 5;
    class T,U future;
```

Technical planning and subsequent stages are **outside the scope** of this library. The Product and Lot levels and batch orchestration are methodological extensions, not native Spec Kit commands.

## 2. Installation

Prerequisites: a project repository, a development agent that can read and write files and load Agent Skills, and a Spec Kit installation compatible with that agent. Follow the official Spec Kit documentation to initialize the project and verify which commands are available. The skills do not replace this installation.

Copy all three complete directories into the skills directory recognized by your agent. For example, from the directory containing this README and the three skills:

```bash
# Replace the path with your project directory.
PROJECT=/path/to/project
mkdir -p "$PROJECT/.agents/skills"
cp -R product-foundation-generator lot-foundation-generator feature-sdd-specify "$PROJECT/.agents/skills/"
```

Use `.agents/skills/` only if your agent recognizes this convention; for Claude Code, the project-level path is generally `.claude/skills/`. Verify that all three skills are discovered before starting. Do not overwrite a customized installation without review.

```text
project/
├── .agents/skills/                 # Example convention
│   ├── product-foundation-generator/
│   ├── lot-foundation-generator/
│   └── feature-sdd-specify/
├── .specify/                       # Spec Kit installation
├── docs/                           # Product and lot documentation
└── specs/                          # Individual specifications
```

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

### Step 2 — Define the Foundation for Lot 01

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

### Step 3 — Generate the Lot Specifications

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

## 4. Documentation Chain and Traceability

```mermaid
flowchart LR
    O[Business Objectives] --> C[Capabilities]
    C --> L[Lots]
    L --> R[Lot Requirements]
    R --> I[Feature Inputs Fxxx]
    I --> S[Individual Specification]
    S --> A[Scenarios and Success Criteria]
    K[Ratified Constitution] -. constrains .-> R
    K -. constrains .-> S
    D[Approved ADRs] -. constrain .-> S
    S --> M[Traceability Reports]
```

```text
project/
├── README.md
├── .specify/memory/constitution.md       # After ratification
├── docs/
│   ├── product-vision.md
│   ├── product-roadmap.md
│   ├── domain-glossary.md
│   ├── architecture/
│   │   ├── architecture-overview.md
│   │   ├── security-model.md
│   │   └── lot-01-mvp.md
│   ├── adr/
│   │   ├── decisions.md
│   │   └── lot-01-decisions.md
│   ├── product-foundation/
│   │   ├── constitution-candidate.md
│   │   ├── clarification-register.md
│   │   └── foundation-generation-report.md
│   ├── requirements/lot-01-mvp.md
│   ├── speckit-inputs/
│   │   ├── constitution-input.md
│   │   └── lot-01/001-authentication.md  # And other inputs
│   └── specification-reports/lot-01/
│       ├── foundation-generation-report.md
│       ├── index.md
│       ├── dependency-matrix.md
│       ├── requirements-traceability.md
│       ├── clarification-register.md
│       ├── consistency-report.md
│       └── generation-report.md
└── specs/001-authentication/            # Example directory name
    ├── spec.md
    └── checklists/requirements.md
```

This directory tree is illustrative, not exhaustive. Actual slugs and paths follow project conventions and the installed Spec Kit version; source identifiers remain stable. LiteLLM integration and observability documents, when available, provide additional context.

## 5. Quality Gates

| Level | Expected Status | Human Review |
|---|---|---|
| Product | READY_FOR_REVIEW then APPROVED | Vision, roadmap, decisions and explicit ratification of the constitution |
| Lot | READY_FOR_SPECIFY | Scope, coverage, dependencies and business questions |
| Feature | READY_FOR_PLAN | Testable requirements, security, traceability, checklist and resolved critical clarifications |

```mermaid
stateDiagram-v2
    [*] --> GENERATED
    GENERATED --> NEEDS_CLARIFICATION: Critical question
    GENERATED --> BLOCKED: Missing prerequisite
    GENERATED --> READY_FOR_PLAN: Checks passed
    NEEDS_CLARIFICATION --> GENERATED: Approved answers
    BLOCKED --> GENERATED: Blocker resolved
    READY_FOR_PLAN --> [*]: Human review
```

This diagram represents readiness statuses, not an implemented state machine. ALREADY_EXISTS indicates a preserved specification; it does not establish its quality or readiness. READY_FOR_PLAN is neither human approval nor authorization to begin technical planning.

## 6. Common Rules and Limitations

- The ratified constitution and approved decisions govern the work; conflicts are reported.
- Assumptions and proposals remain explicit. No critical security, privacy or scope decisions are invented.
- Existing documents and local changes are protected. No commits, pushes, merges or destructive Git operations without explicit authorization.
- In batch mode, verify actual branches and paths; do not assume all specifications are present in the same working tree.
- If a Spec Kit command cannot be invoked, use its documented equivalent where possible and report the limitation.
- The skills do not perform technical planning, task generation or implementation. These stages must be initiated separately after approval.

The three skills are declarative instructions, not a standalone executable orchestrator. Their behavior depends on the agent, its permissions and the Spec Kit version. This tutorial describes expected results; it has not been executed against a real repository.

## 7. Individual Skill Documentation

- [Product Foundation Generator — installation and usage](product-foundation-generator/README.md)
- [Lot Foundation Generator — installation and usage](lot-foundation-generator/README.md)
- [Feature SDD Specify v2 — installation and usage](feature-sdd-specify/README.md)

**Next step:** after approving the specifications, separately run the Spec Kit technical planning workflow (`/speckit.plan` if available in your installation), followed by the appropriate delivery stages.
