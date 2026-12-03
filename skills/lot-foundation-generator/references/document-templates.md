# Document templates

Adapt headings to repository conventions without losing substantive coverage. Use actual project facts, not placeholder filler. Mark status and provenance of requirements and decisions.

## Lot requirements

- Title, document status, executive summary, context, problem, objectives and business value
- Stakeholders and personas; in/out of scope; capabilities and primary journeys
- Functional and non-functional requirements with stable IDs and status
- Business rules; security and authorization; ownership, privacy and retention; governance and operations
- Feature breakdown and dependencies; previous/future lot boundaries
- Measurable success criteria; risks, constraints, assumptions, open questions and completion criteria

## Lot architecture

- Title and status; context, drivers and existing capabilities
- Target logical architecture and component responsibilities; domain and integration boundaries
- Data architecture, ownership and flows; security, authorization and trust boundaries
- Failure handling, resilience, observability, audit, scalability and deployment considerations
- Alternatives, proposed technology choices, required POCs and validation criteria
- Risks, dependencies, evolution strategy and open architecture questions

Include meaningful Mermaid diagrams with accurate boundaries.

## ADR register

For each ADR: unique ID, title, status, context, problem, drivers, alternatives, decision, rationale, positive and negative consequences, risks, dependencies, validation criteria and POC if needed.

Statuses: ACCEPTED, PROPOSED, EXPERIMENT_REQUIRED, DEFERRED, REJECTED, SUPERSEDED. ACCEPTED requires explicit evidence of approval.

## Feature input (one file per feature)

# FXXX — Feature name

- Metadata: ID, lot, status, priority, dependencies, related requirement IDs and ADRs
- Context and objective; stakeholders; in/out of scope; business capabilities
- Prioritized user stories: As a [persona], I want [capability], so that [value]
- Functional requirements with stable IDs; business rules
- Security and authorization; data ownership, confidentiality, retention and privacy
- Non-functional requirements; edge cases and failure behavior
- Given/When/Then acceptance scenarios, including positive and negative authorization cases where relevant
- Measurable success criteria; dependencies; assumptions; clarification questions
- Spec Kit generation instructions: scope, source references and exclusions; defer implementation details

This is a brief for specify, not a final spec.md. Avoid invented metrics: mark proposed targets and unresolved thresholds.

## Foundation generation report

- Lot summary and source inventory
- Generated and updated files, skipped files and conflicts
- Feature inventory and dependency matrix; requirement-to-feature traceability matrix
- Proposed processing order; ADR inventory and required POCs
- Assumptions and consolidated clarification questions
- Consistency checks and evidence; known limitations
- Per-feature readiness and blockers; next actions
