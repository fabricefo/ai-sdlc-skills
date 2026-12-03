# Product foundation quality gate
Record PASS, FAIL, NOT_VERIFIED or NOT_APPLICABLE with evidence for each check.
- Product problem, target users and value are clear; objectives link to capabilities and lots.
- Success measures are observable; unknown targets are explicitly TBD, not fabricated.
- Scope and exclusions are consistent across documents.
- All confirmed requirements are traceable; derived/proposed claims are labeled.
- Roadmap IDs are stable; dependencies exist or are identified as external; no unexplained cycles.
- Each lot has outcome and entry/exit criteria; no feature-level decomposition.
- Architecture respects confirmed constraints and distinguishes logical from physical design.
- Security, privacy, ownership and operational risks are addressed or recorded as open.
- ADR statuses match evidence; no invented approvals.
- Constitution principles are durable and testable; candidate is clearly unratified unless explicitly approved.
- Existing approved documents and unrelated Git changes are preserved.
- All reported files exist; internal references resolve or are labeled pending.
- Critical questions have impact and affected lots; readiness is not overstated.
- No feature specs, technical plans, tasks or code were generated.

Readiness: DRAFT for incomplete work; NEEDS_CLARIFICATION for critical unresolved questions; READY_FOR_REVIEW for complete candidate with checks passed; APPROVED only after explicit approval and verification. Per-lot handoff is READY_FOR_LOT_FOUNDATION only when relevant baseline is approved and critical prerequisites resolved; otherwise NEEDS_CLARIFICATION or BLOCKED. Noncritical technical experiments can remain open.
