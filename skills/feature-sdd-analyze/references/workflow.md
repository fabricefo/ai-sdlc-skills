# Workflow

Read upstream gates, constitution, ADRs, standards, specs, plans, contracts, tasks and package records. Run installed speckit.analyze or equivalent read-only review. Map every requirement and acceptance scenario to design, task and planned test; identify omissions, contradictions, ambiguity, duplicate ownership, broken references, cycles, migration conflicts, missing security and privacy tests, unresolved ADRs and unverified feasibility. Validate package schema and semantic coverage. Classify findings BLOCKING, HIGH, MEDIUM, LOW with artifact location, impact, owner and proposed correction. Never edit analyzed artifacts; return corrections to owning skill. Any constitution violation or critical unresolved gap blocks readiness; record approved exceptions only with authority, scope, expiry and compensating controls. Review cross-feature dependencies even in FEATURE mode. No code or remote writes.

## Reports
Write `docs/analysis-reports/lot-NN/` (validation uses feature subdirectories):
- `requirements-coverage.md`
- `constitution-compliance.md`
- `cross-feature-consistency.md`
- `findings.md`
- `implementation-readiness.md`

Include inventory, source mapping, evidence, blockers, exact output paths, and readiness. Preserve prior evidence and unrelated scope.
