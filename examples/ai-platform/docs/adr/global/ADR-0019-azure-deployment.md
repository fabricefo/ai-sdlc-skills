# ADR-0019 — Azure deployment

- Status: ACCEPTED
- Scope: AI Platform / global
- Owner: TBD
- Source: product workshops and subsequent architecture proposals; existing `docs/adr/decisions.md` must be reconciled.
- Approval evidence: Explicit workshop constraint only; see decision and verification below. Formal ADR ratification pending.

## Context
The internal Azure-hosted AI Platform must support incremental delivery, enterprise governance and future agent/workflow capabilities without speculative implementation.

## Decision or proposal
Azure is the confirmed cloud. Container Apps, Flexible Server, networking and regions remain proposed pending landing-zone review.

## Alternatives
AKS; App Service; other Azure services. Evaluate against security, operational complexity, team skills and lifecycle cost; no comparative benchmark has been performed.

## Consequences
This choice constrains applicable feature plans. Record integration costs, operational ownership and exceptions during engineering review. Unapproved details must not become mandatory through this record.

## Verification and open gates
Validate SSE, private networking, recovery and load. Workshop confirmed Azure only. Evidence pending; no live validation performed. Determine accountable owner and approval date before treating unresolved design choices as binding.

## Supersession
None recorded; reconcile with existing ADR register before adoption.
