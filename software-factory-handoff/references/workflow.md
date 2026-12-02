# Workflow

Read approved analysis, package and verified issue mapping, engineering and execution policies, accepted ADRs and explicit execution approval. Resolve repository identity and full approved commit SHA; verify commit exists and each relative artifact path is a tracked file at that revision (expand directories to files; reject traversal). Verify approval binds scope and revision, dependencies resolve, and no upstream gate is stale. Use execution-contract.schema.json exactly: schema_version, work_package_id, repository, revision, artifact_paths, task_ids, adr_ids, depends_on, approval_ref, execution, quality_gates, expected_outputs. Require approved timeout and max attempts; no invented defaults for authorization. Enforce isolated workspace and false direct merge, production deployment and architecture changes. Record cost/network/credential restrictions in pinned execution policy referenced by artifact_paths. Write one contract per package under docs/delivery/lot-NN/execution-contracts/. Validate schema and semantic consistency with package and mapping. Record digest and approval evidence in handoff report; verify factory can access pinned revision without exposing secrets. Pending dependencies may be declared but factory must verify completion before scheduling; no dispatch or code. Missing approval or commit blocks READY_FOR_EXECUTION.

## Reports
Write `docs/delivery/lot-NN/` (validation uses feature subdirectories):
- `handoff-report.md`

Include inventory, source mapping, evidence, blockers, exact output paths, and readiness. Preserve prior evidence and unrelated scope.
