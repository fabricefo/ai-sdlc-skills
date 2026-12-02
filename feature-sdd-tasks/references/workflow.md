# Workflow

Read approved specs, plans, contracts, research, ADRs and Definition of Done. Verify current gate evidence. Use installed speckit.tasks independently per feature. Preserve task IDs across reruns; qualify local IDs by feature for cross-feature references. Include setup, prerequisites, user-story slices, tests, negative security cases, migrations, docs and operational checks as applicable. Each task has objective, files or component, dependencies, completion evidence and requirement references; use installed syntax and companion traceability if necessary. Identify parallel tasks only when no dependency or conflicting file ownership exists. Generate tasks.md; group into independently testable work packages with stable Fxxx-WPxxx IDs, default WORK_PACKAGE granularity. Write docs/delivery/lot-NN/work-packages.json conforming to schema; each task exactly once, feature-local task IDs, dependencies on package IDs, no cycles or unknown references (resolve external packages from their lot). Preserve approved packages, report changed scope. TASK and FEATURE granularity optional; FEATURE may not conceal dependency cycles. Do not call GitLab or implement code.

## Reports
Write `docs/task-reports/lot-NN/` (validation uses feature subdirectories):
- `dependency-graph.md`
- `execution-order.md`
- `parallelization-plan.md`
- `shared-tasks.md`
- `task-generation-report.md`

Include inventory, source mapping, evidence, blockers, exact output paths, and readiness. Preserve prior evidence and unrelated scope.
