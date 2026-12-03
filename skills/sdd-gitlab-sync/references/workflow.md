# Workflow

Use DRY_RUN by default; supported modes DRY_RUN, PUBLISH, RECONCILE, STATUS, AUDIT (OPERATION parameter separate from scope MODE). Discover actual GitLab host, project ID, version/edition, authenticated API capabilities and permissions; never assume epics or work items supported. Use available approved connector or authenticated API client; if unavailable produce local diff and BLOCKED, never claim remote writes. Read approved analysis and work-packages.json; verify exact approved revision. Map lot to milestone, feature to parent issue when supported, package to issue; fallback ordinary issue and dependency metadata. Include stable marker `sdd:<project-id>:<work-package-id>`, pinned revision, task references, acceptance evidence and dependency links. Dry-run lists exact creates/updates/links and managed fields; bind approval to diff digest and target project. PUBLISH/RECONCILE require explicit approval of current diff, recheck remote state before writing. Serialize writes per project, search marker and mapping before create; ambiguous timeout requires lookup before retry; duplicate markers block. Preserve human comments, assignments and status; update only agreed managed fields. Never delete or close issues automatically. STATUS/AUDIT read only. Validate mapping schema and uniqueness; persist verified IDs incrementally in docs/delivery/lot-NN/issue-mapping.json; report partial failures and drift. No secrets in artifacts, no execution trigger.

## Reports
Write `docs/delivery/lot-NN/` (validation uses feature subdirectories):
- `synchronization-report.md`

Include inventory, source mapping, evidence, blockers, exact output paths, and readiness. Preserve prior evidence and unrelated scope.
