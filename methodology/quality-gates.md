# Quality gates

Every gate records scope, input revision/digests, evidence paths, reviewer, timestamp, unresolved findings and outcome. PASS requires actual evidence; missing evidence is BLOCKED, not PASS. Readiness is not authorization to execute.

| Gate | Required evidence | Successful state |
|---|---|---|
| Product | Approved scope, roadmap, ratified constitution | APPROVED |
| Engineering | Approved applicable standards and ADRs, no blocking gaps | ENGINEERING_READY |
| Lot | Approved boundaries, inputs and dependency graph | READY_FOR_SPECIFY |
| Specify | Testable requirements, checklist, critical clarifications resolved | READY_FOR_PLAN |
| Plan | Design artifacts, accepted applicable ADRs, feasibility evidence | READY_FOR_TASKS |
| Tasks | Requirement coverage, stable IDs, acyclic dependencies | READY_FOR_ANALYZE |
| Analyze | No blocking inconsistencies or constitution violations | READY_FOR_IMPLEMENT |
| Publish | Authorized dry-run diff, verified issue mapping | PUBLISHED |
| Handoff | Approved immutable revision, valid contract, dependencies identified | READY_FOR_EXECUTION |
| Execute | MR and actual build/test evidence for exact revision | READY_FOR_VALIDATION |
| Validate | Independent acceptance and security evidence | VALIDATED |
| Release | Integrated tests, migrations, rollback, operational approval | READY_FOR_RELEASE |

Blocking findings cannot be waived by an agent. Record approved exceptions with scope, owner, expiration and compensating controls; constitutional changes require amendment. Release recommendation is separate from deployment approval.
