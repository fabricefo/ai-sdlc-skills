# Software Factory and Agent Console — reference documentation

## Status and scope

This directory describes a **target architecture** for an agentic Software Factory and an Agent Console to prepare, authorize, monitor and audit the execution of work from the SDD cycle.

It does not describe an already implemented application. The current library provides eleven declarative skills, JSON v1.0 contracts, methodology and examples. It does not provide an executable orchestrator, web interface, scheduling engine, or active GitLab integration.

The documents systematically distinguish:

- **Current base**: artifacts present in this library and rules already defined;
- **Target**: expected behavior of the future system, independently of the technologies;
- **Implementation choice**: decisions to be made later via ADR, prototypes and operating constraints.

## Objective

The target must make the following chain visible and governable:

```text
Intent approved
  → immutable execution contract
  → explicit authorization
  → isolated execution attempt
  → results and evidence linked to a revision
  → independent validation
  → release decision
```

The Agent Console is an operational view of this system. It is neither the source of authority for specifications nor a way to bypass GitLab, runtime policies, or human approvals.

## Guiding principles

1. **Intent, authority, execution and proof are separate.**
2. **Readiness is not authorization.** A `READY_FOR_EXECUTION` status does not trigger anything by itself.
3. **Every execution is linked to an identifiable contract, revision, and attempt.**
4. **External systems remain authorities in their domain.** The repository carries approved artifacts; GitLab carries the operational work; the Factory carries the runs; independent validation is authoritative for acceptance.
5. **Events describe immutable facts.** Console views are reconstructable projections.
6. **Sensitive checks are deterministic and outside the agent prompt.**
7. **No secrets, tokens or unnecessary sensitive content are copied into events or contracts.**
8. **The Factory is replaceable.** Business contracts and APIs do not depend on an agent provider, a queue engine or a UI framework.
9. **Human and machine actions are attributable and auditable.**
10. **The MVP favors supervision and security over autonomy.**

## Documentation map

| Document | Content |
|---|---|
| [Vision, Personas, and Use Cases](vision-personas-use-cases.md) | Problem, objectives, users, workflows, limits |
| [Logical Architecture](logical-architecture.md) | Control/context/execution/evidence planes, components, responsibilities, flows |
| [Event Model](event-model.md) | Envelope, taxonomy, correlation, ordering, retention, projections |
| [Target API](target-api.md) | Resources, commands, queries, errors, events, and conventions |
| [Security and Observability](security-observability.md) | Threat Model, controls, audit, telemetry, conceptual SLOs |
| [MVP and Backlog](mvp-backlog.md) | Initial scope, epics, user stories and acceptance criteria |

## Relationship with existing artifacts

| Existing item | Role in the target |
|---|---|
| `work-packages.json` | Approved breakdown of work |
| `issue-mapping.json` | Verified link between work package and GitLab issue |
| `execution-contract.schema.json` v1.0 | Current reference input contract |
| `handoff-report.md` | Evidence of preparation and readiness |
| MR, commit and CI artifacts | Evidence produced by execution |
| Validation reports | Independent acceptance authority |
| Status templates and quality gates | Projection and decision rules |

The target introduces additional identifiers and contracts—including `contract_id`, `run_id`, `attempt_id`, and an outcome contract—without retroactively changing the meaning of the current v1.0 schema.

## Target/implementation boundary

### Normative target

- capabilities and responsibilities of components;
- security, authorization and traceability invariants;
- semantics of resources, commands, events and statuses;
- MVP acceptance criteria.

### Not decided at this stage

- language, frontend or backend framework;
- relational database, document store, graph database, or event store;
- message broker and streaming protocol;
- identity provider;
- precise GitLab integration mechanism;
- agent engine, sandbox, secrets system or observability platform;
- monolithic, modular or distributed deployment.

These choices must be evaluated after requirements validation, with explicit ADR and demonstration that the invariants of this documentation are preserved.
