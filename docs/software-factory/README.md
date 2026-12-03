# Software Factory

## Purpose

This section defines the target boundary between approved SDD design artefacts and governed agentic execution.

The architecture keeps the execution platform replaceable by using explicit contracts, stable domain identities and evidence-based results. It does not make an agent, issue tracker or user interface the authority for design or acceptance.

## Reference flow

```mermaid
flowchart LR
    S[Approved SDD artefacts] --> H[Software Factory Handoff]
    G[Verified GitLab mapping] --> H
    H --> C[Revision-pinned execution contract]
    A[Independent dispatch authorization] --> O[Software Factory Orchestrator]
    C --> O
    O --> X[Isolated executor and agents]
    X --> R[Execution result and evidence]
    R --> V[Independent validation]
    V --> L[Release readiness]
```

## Components

### Handoff

The [handoff pattern](handoff.md) resolves approved context into bounded execution contracts. It verifies upstream readiness, revision-pins artefacts and reports blockers. It stops before dispatch.

Related skill: [`software-factory-handoff`](../../skills/software-factory-handoff/).

### Orchestrator

The orchestrator is a **contract consumer and context-engineering layer**. It verifies the contract at the point of use, checks authorization, dependencies, atomic claims, policies and budgets, then assembles a revision-pinned context manifest for a compatible executor.

It owns run and attempt coordination, timeouts, bounded retries, cancellation, event normalization, result reconciliation and evidence completeness. It does not own requirements, architectural approval, merge, deployment or independent acceptance.

Related skill: [`software-factory-orchestrator`](../../skills/software-factory-orchestrator/).

### Executors and agents

Executors perform work in isolated environments. Agents receive only the authorized context and capabilities needed for the attempt. Repository text, issue descriptions, generated prompts and tool output remain untrusted inputs.

### Evidence and validation

A completed executor call is not a validated implementation. Results must identify the actual implementation revision and attach verifiable evidence for required outputs and quality gates. The independent validation workflow decides whether the approved intent has been satisfied.

### Agent Activity Console

The [Agent Activity Console architecture](agent-console/README.md) describes a future application for:

- discovering work packages and runs;
- reviewing contracts, revisions, policies and approvals;
- launching authorized commands;
- interacting with agents within a run without silently changing scope;
- visualizing agent/sub-agent topology, events, context provenance and tool activity;
- inspecting budgets, attempts, artefacts, evidence and reconciliation findings;
- pausing, resuming, cancelling or retrying under policy control.

The Console is a governed client of the control and evidence planes. It is not a new source of truth.

## Trust boundaries

| Authority | Owns | Must not be replaced by |
|---|---|---|
| Design authority | Requirements, plans, tasks and ADRs | Agent inference or issue text |
| Approval authority | Scope- and revision-bound permission | Readiness status or UI action |
| Software Factory | Runs, attempts and execution state | GitLab issue status |
| Independent validation | Acceptance against requirements and evidence | Factory success or a green pipeline alone |
| Release authority | Release decision | Validation alone |

## Current and proposed artefacts

### Current reference artefacts

- [`execution-contract.schema.json`](../../schemas/execution-contract.schema.json)
- [`work-package.schema.json`](../../schemas/work-package.schema.json)
- [`issue-mapping.schema.json`](../../schemas/issue-mapping.schema.json)
- handoff reports, issue mappings and example contracts under [`../../examples/`](../../examples/)

### Proposed evolution

- immutable `contract_id` and contract revision;
- authenticated contract provenance and artefact digests;
- explicit design and implementation-base revisions;
- structured, enforceable resource budgets;
- dispatch identity, claims and replay protection;
- a versioned execution-result contract;
- event and evidence envelopes for the Agent Activity Console.

These proposals require separate schemas and compatibility decisions before becoming normative.

## Architecture documents

- [Handoff pattern](handoff.md)
- [Agent Console vision and personas](agent-console/vision-personas-use-cases.md)
- [Logical architecture](agent-console/logical-architecture.md)
- [Event model](agent-console/event-model.md)
- [Target API](agent-console/target-api.md)
- [Security and observability](agent-console/security-observability.md)
- [MVP and prioritized backlog](agent-console/mvp-backlog.md)
