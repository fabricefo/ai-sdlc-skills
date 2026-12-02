# ADR-0014 — Permission synchronization

- Status: EXPERIMENT_REQUIRED
- Scope: AI Platform / global
- Owner: TBD
- Source: product workshops and subsequent architecture proposals; existing `docs/adr/decisions.md` must be reconciled.
- Approval evidence: None; human review required.

## Context
The internal Azure-hosted AI Platform must support incremental delivery, enterprise governance and future agent/workflow capabilities without speculative implementation.

## Decision or proposal
Evaluate transactional outbox and reconciliation with immediate local revocation and no new grants before confirmation.

## Alternatives
Synchronous-only provisioning; CDC. Evaluate against security, operational complexity, team skills and lifecycle cost; no comparative benchmark has been performed.

## Consequences
This choice constrains applicable feature plans. Record integration costs, operational ownership and exceptions during engineering review. Unapproved details must not become mandatory through this record.

## Verification and open gates
Test retries, ordering, drift, outage and stale grant prevention. Evidence pending; no live validation performed. Determine accountable owner and approval date before treating unresolved design choices as binding.

## Supersession
None recorded; reconcile with existing ADR register before adoption.
