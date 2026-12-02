# ADR-0011 — Resource authorization

- Status: ACCEPTED
- Scope: AI Platform / global
- Owner: TBD
- Source: product workshops and subsequent architecture proposals; existing `docs/adr/decisions.md` must be reconciled.
- Approval evidence: Explicit workshop constraint only; see decision and verification below. Formal ADR ratification pending.

## Context
The internal Azure-hosted AI Platform must support incremental delivery, enterprise governance and future agent/workflow capabilities without speculative implementation.

## Decision or proposal
Use application-managed groups, customizable roles and group-only AI grants; no implicit admin access to private conversations. Role assignment and deny semantics require design approval.

## Alternatives
Direct user AI grants; Entra-only groups. Evaluate against security, operational complexity, team skills and lifecycle cost; no comparative benchmark has been performed.

## Consequences
This choice constrains applicable feature plans. Record integration costs, operational ownership and exceptions during engineering review. Unapproved details must not become mandatory through this record.

## Verification and open gates
Test negative authorization and group revocation. Workshop confirmed group-only AI grants and customizable roles. Evidence pending; no live validation performed. Determine accountable owner and approval date before treating unresolved design choices as binding.

## Supersession
None recorded; reconcile with existing ADR register before adoption.
