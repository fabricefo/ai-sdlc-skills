# Specification content and quality gate

Each independent specification must include, using the installed template:

- Stable feature identifier and title, business objectives and scope.
- Prioritized user stories and independently testable user journeys.
- Given/When/Then acceptance scenarios, including negative authorization cases when applicable.
- Functional requirements with unique stable identifiers (qualify by feature ID in cross-feature reports).
- Relevant non-functional requirements, business rules and constraints.
- Key conceptual domain entities, not physical database schema.
- Authorization, security, privacy and data ownership requirements.
- Edge cases and failure scenarios.
- Dependencies and explicit scope exclusions.
- Measurable, technology-independent success criteria.
- Explicit assumptions and unresolved clarification points.

## Per-feature checklist

Use installed requirements checklist format. Record PASS, FAIL, PENDING or N/A with evidence or rationale (map to installed checkbox conventions without marking pending items checked).

- Template compliance and complete mandatory sections.
- Traceability to source input; every confirmed requirement covered or explicitly deferred with approval or flagged as unresolved.
- Clear, testable requirements and independently verifiable journeys.
- Measurable success criteria; no invented targets presented as approved.
- Constitution and approved decision compliance.
- No premature technical design or future-lot scope.
- Security, authorization, privacy and ownership boundaries explicit where applicable.
- Positive, negative and failure scenarios covered.
- Assumptions distinguished from decisions; material ambiguities registered.
- Dependencies and exclusions explicit; references valid or marked future.

## Cross-feature review

Check responsibility overlaps, dependency consistency and cycles, shared terminology, authorization, ownership, approved decisions, source coverage and hidden ambiguities. Correct only newly generated drafts or explicitly authorized existing specs. Report conflicts with protected artifacts. In FEATURE mode compare selected feature with relevant existing specs and briefs; label review partial and do not claim unreviewed features pass.

READY_FOR_PLAN requires sufficiently complete requirements, all applicable quality checks passed, no unresolved material questions or blocking conflicts. Open technical choices may remain if they do not prevent functional specification. Human approval is separate.
