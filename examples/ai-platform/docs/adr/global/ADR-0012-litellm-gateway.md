# ADR-0012 — Exclusive LiteLLM gateway

- Status: ACCEPTED
- Scope: AI Platform / global
- Owner: TBD
- Source: product workshops and subsequent architecture proposals; existing `docs/adr/decisions.md` must be reconciled.
- Approval evidence: Explicit workshop constraint only; see decision and verification below. Formal ADR ratification pending.

## Context
The internal Azure-hosted AI Platform must support incremental delivery, enterprise governance and future agent/workflow capabilities without speculative implementation.

## Decision or proposal
All LLM access goes through LiteLLM; technical model configuration stays in gateway, desired access and catalog in application.

## Alternatives
Direct provider calls. Evaluate against security, operational complexity, team skills and lifecycle cost; no comparative benchmark has been performed.

## Consequences
This choice constrains applicable feature plans. Record integration costs, operational ownership and exceptions during engineering review. Unapproved details must not become mandatory through this record.

## Verification and open gates
Verify network boundary and invocation path. Workshop confirmed exclusive gateway and ownership. Evidence pending; no live validation performed. Determine accountable owner and approval date before treating unresolved design choices as binding.

## Supersession
None recorded; reconcile with existing ADR register before adoption.
