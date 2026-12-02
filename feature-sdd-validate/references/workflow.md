# Workflow

Read pinned execution contract, approved spec/plan/tasks/ADRs, MR, implementation commit, pipeline and test artifacts. Verify evidence belongs to exact revision and approved scope; inspect code diff and dependency changes. Prefer independent reviewer context; disclose if same agent. Run authorized safe tests in isolated environment or retrieve trustworthy CI evidence; record commands, exit codes, revision, artifact links and limitations. Map every acceptance scenario and requirement to actual evidence, including negative authorization, privacy, failure, migration and regression cases; verify architecture, security and performance where applicable. No production testing or secret disclosure. Do not change implementation, tests or approved requirements to obtain pass. Missing mandatory evidence BLOCKED; observed failure FAILED or NEEDS_REWORK with actionable findings. Write per-feature reports under docs/validation-reports/lot-NN/Fxxx/; lot mode also summarize cross-feature integration. Never infer success from completed tasks or green pipeline alone.

## Reports
Write `docs/validation-reports/lot-NN/` (validation uses feature subdirectories):
- `acceptance-report.md`
- `test-evidence.md`
- `requirements-coverage.md`
- `security-validation.md`
- `architecture-compliance.md`
- `validation-report.md`

Include inventory, source mapping, evidence, blockers, exact output paths, and readiness. Preserve prior evidence and unrelated scope.
