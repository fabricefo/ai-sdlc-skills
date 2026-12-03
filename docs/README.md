# Documentation

This documentation explains how the AI SDLC skills fit together, which artefacts they exchange, and how the design workflow can connect to a governed Software Factory.

## Start here

- [Getting started](getting-started.md) — prerequisites, roots, lifecycle and first invocation.
- [End-to-end tutorial](tutorial.md) — detailed example from product foundation to release readiness.
- [Skills catalogue](skills-catalog.md) — responsibilities, inputs, outputs and gates.
- [Repository structure](repository-structure.md) — ownership and placement conventions.

## Methodology

- [SDD lifecycle](methodology/sdd-lifecycle.md)
- [Artefact contracts](methodology/artifact-contracts.md)
- [Traceability model](methodology/traceability-model.md)
- [Status model](methodology/status-model.md)
- [Quality gates](methodology/quality-gates.md)
- [ADR governance](methodology/adr-governance.md)
- [GitLab integration](methodology/gitlab-integration.md)
- [Software Factory integration](methodology/software-factory-integration.md)

## Software Factory

- [Software Factory overview](software-factory/README.md)
- [Execution contract handoff](software-factory/handoff.md)
- [Agent Activity Console](software-factory/agent-console/README.md)
- [Console logical architecture](software-factory/agent-console/logical-architecture.md)
- [Console event model](software-factory/agent-console/event-model.md)
- [Console target API](software-factory/agent-console/target-api.md)
- [Security and observability](software-factory/agent-console/security-observability.md)
- [MVP and backlog](software-factory/agent-console/mvp-backlog.md)

## Normative versus proposed content

The schemas under [`../schemas/`](../schemas/) and explicit requirements in skill files define the current exchange formats and workflow boundaries. The Agent Activity Console and several Software Factory capabilities are target architecture proposals, not implemented services.

When a proposal conflicts with a published schema, treat the published schema version as authoritative until a new compatible version is approved.
