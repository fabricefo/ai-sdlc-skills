# Consolidated reports

Write under `docs/specification-reports/lot-NN/` or established equivalent. Use stable feature IDs and preserve unrelated entries. In FEATURE mode create missing reports if needed, mark partial coverage, and distinguish discovered from selected and reviewed features.

| File | Required contents |
|---|---|
| index.md | All discovered IDs, selection, source paths, actual spec/checklist paths, branches, integration status, status and readiness |
| dependency-matrix.md | Feature ID, prerequisite ID, dependency type, known contract, blocker, processing order |
| requirements-traceability.md | Source file and requirement ID or heading, target feature and spec requirement ID, coverage status, deferral reason and approval if any |
| clarification-register.md | Stable question ID, affected features, question, impact, options, pending/answered status, approved answer and provenance |
| consistency-report.md | Scope reviewed, overlap/dependency/terminology/security/ownership/coverage findings, evidence, corrections and unresolved conflicts |
| generation-report.md | Mode, expected and actual scope, discovered and selected features, execution order and progress, actual outputs and branches, source mapping, validation results, missing/skipped specs, assumptions, open questions, fallback/limitations and readiness |

## Status semantics

- GENERATED: new draft exists, quality review pending.
- NEEDS_CLARIFICATION: material unresolved business question prevents readiness.
- READY_FOR_PLAN: applicable quality checks passed and no material ambiguity or blocking conflict.
- BLOCKED: missing prerequisite, contradiction or unsafe operation prevents completion.
- ALREADY_EXISTS: existing spec preserved; record reviewed readiness separately or unknown if not reviewed.

Record blocking reasons even when multiple statuses could apply; use BLOCKED for inability to complete, NEEDS_CLARIFICATION for a usable draft with unresolved material questions. Report actual verification evidence, not assumed completion. Do not start technical planning.
