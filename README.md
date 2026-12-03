# AI SDLC Skills

A technology-independent library of declarative skills, schemas, examples and architecture guidance for governed specification-driven delivery with AI agents.

The repository separates five concerns:

1. **Design authority** — product foundations, engineering foundations, specifications, plans and tasks.
2. **Work management** — GitLab issues, assignments and delivery status.
3. **Execution contracts** — revision-pinned scope, policy and evidence requirements.
4. **Software Factory** — governed orchestration and bounded execution by replaceable agents.
5. **Independent validation** — verification against approved intent and actual evidence.

> The skills and architecture documents are reference workflows. This repository does not ship a running Software Factory, Agent Console, GitLab client or autonomous deployment platform.

## Repository map

```text
.
├── skills/                 Declarative skills for the delivery lifecycle
├── docs/                   Guides, methodology and target architecture
├── schemas/                Versioned JSON contracts
└── examples/               Example delivery artefacts and contracts
```

- [Documentation portal](docs/README.md)
- [Getting started](docs/getting-started.md)
- [Skills catalogue](docs/skills-catalog.md)
- [Repository structure](docs/repository-structure.md)
- [Shared methodology](docs/methodology/sdd-lifecycle.md)
- [Software Factory architecture](docs/software-factory/README.md)
- [Agent Activity Console](docs/software-factory/agent-console/README.md)

## Lifecycle

```mermaid
flowchart LR
    A[Product and engineering foundations] --> B[Feature specification]
    B --> C[Technical plan]
    C --> D[Tasks and work packages]
    D --> E[Consistency analysis]
    E --> F[GitLab synchronization]
    F --> G[Execution contract handoff]
    G --> H[Software Factory orchestration]
    H --> I[Independent validation]
    I --> J[Release readiness]
```

The key governance rule is:

> **Readiness is not authorization.** A prepared contract may be ready for execution, but dispatch still requires separately verifiable authorization.

## Skills

| Stage | Skill | Purpose |
|---|---|---|
| Foundation | [`product-foundation-generator`](skills/product-foundation-generator/) | Establish product vision, scope and governance |
| Foundation | [`engineering-foundation-generator`](skills/engineering-foundation-generator/) | Establish engineering principles, standards and ADR governance |
| Increment | [`lot-foundation-generator`](skills/lot-foundation-generator/) | Define a coherent delivery increment |
| Specification | [`feature-sdd-specify`](skills/feature-sdd-specify/) | Produce or refine a feature specification |
| Planning | [`feature-sdd-plan`](skills/feature-sdd-plan/) | Create the technical implementation plan |
| Decomposition | [`feature-sdd-tasks`](skills/feature-sdd-tasks/) | Create implementation tasks and work packages |
| Analysis | [`feature-sdd-analyze`](skills/feature-sdd-analyze/) | Check cross-artefact consistency and readiness |
| Publication | [`sdd-gitlab-sync`](skills/sdd-gitlab-sync/) | Prepare and reconcile GitLab issue publication |
| Handoff | [`software-factory-handoff`](skills/software-factory-handoff/) | Generate revision-pinned execution contracts |
| Orchestration | [`software-factory-orchestrator`](skills/software-factory-orchestrator/) | Consume authorized contracts and coordinate bounded execution |
| Validation | [`feature-sdd-validate`](skills/feature-sdd-validate/) | Independently validate implementation evidence |
| Release | [`release-readiness`](skills/release-readiness/) | Assess lot-level release readiness |

See the [skills catalogue](docs/skills-catalog.md) for inputs, outputs, gates and boundaries.

## Contract boundary

The current reference contract is defined by [`schemas/execution-contract.schema.json`](schemas/execution-contract.schema.json). It identifies the approved work package, exact Git revision, allowed tasks, applicable ADRs, dependencies, execution restrictions, quality gates and expected evidence.

A valid JSON document is not sufficient authorization. A real integration must also verify:

- repository and commit existence;
- tracked files at the pinned revision;
- approval scope, issuer, validity and revocation state;
- dependency completion and atomic work claims;
- runtime enforcement of isolation, network, secret, time and budget limits;
- evidence provenance and implementation revision.

## Software Factory and Agent Activity Console

The [Software Factory documentation](docs/software-factory/README.md) defines a target architecture in which:

- the **handoff** prepares immutable execution inputs;
- the **orchestrator** consumes contracts and builds revision-pinned context manifests;
- isolated **executors and agents** perform bounded work;
- an **evidence plane** records events, artefacts and results;
- the **Agent Activity Console** exposes governed interaction, timelines, topology, context provenance, tools, budgets and evidence without becoming a source of authority.

The application is documented as a target architecture and prioritized backlog. No frontend or backend implementation is included yet.

## Using the library

1. Clone the repository.
2. Select the skill matching the current lifecycle stage.
3. Read its `README.md`, then provide the inputs required by its `SKILL.md`.
4. Keep methodology and schema roots explicit:

```text
METHODOLOGY_ROOT=<repository>/docs/methodology
SCHEMA_ROOT=<repository>/schemas
```

5. Preserve upstream artefacts and stop when a required gate, approval or source is missing.

Detailed instructions: [Getting started](docs/getting-started.md).

## Design principles

- Stable artefact identities and explicit lifecycle gates.
- Exact Git revision pinning for approved context.
- Strong separation between design, execution, validation and release authority.
- Least privilege, bounded attempts and externally enforced policy.
- Replaceable execution engines behind stable contracts.
- Append-only activity evidence and reconstructable projections.
- No fabricated approvals, test results, issue mappings or completion status.
- No direct merge or production deployment without separate governance.

## Status

This repository is an architecture and workflow reference. The current schemas are versioned independently from proposed future capabilities such as a result contract, authenticated contract provenance and separate design/base revisions.

Contributions should preserve technology independence, explicit trust boundaries and backward compatibility of published contracts.
