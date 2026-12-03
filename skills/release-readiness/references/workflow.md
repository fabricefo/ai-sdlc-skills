# Workflow

LOT mode only. Inventory required features and approved exclusions; verify each validation gate at release candidate revision or prove unchanged relevant content and rerun affected checks. Inspect integrated build, end-to-end and regression tests, security findings, dependency scans, migrations and rollback/restore evidence, capacity, monitoring, alerts, runbooks, support ownership, privacy and retention, release notes and operational approvals. Verify deployment target and release candidate SHA, configuration readiness without exposing secrets. Record residual risks, owners, deadlines and approved exceptions. Recommend GO only with all mandatory evidence and approvals; CONDITIONAL_GO lists conditions and remains non-ready until verified; NO_GO for blocking failures. Missing evidence is BLOCKED. Generate release report, acceptance matrix, operational checklist, rollback review and release notes; no deployment, tag, merge or production changes.

## Reports
Write `docs/release-reports/lot-NN/` (validation uses feature subdirectories):
- `release-report.md`
- `acceptance-matrix.md`
- `operational-checklist.md`
- `rollback-review.md`
- `release-notes.md`

Include inventory, source mapping, evidence, blockers, exact output paths, and readiness. Preserve prior evidence and unrelated scope.
