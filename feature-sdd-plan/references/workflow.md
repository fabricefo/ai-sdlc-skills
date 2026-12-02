# Workflow

Read ratified constitution, approved engineering foundation, global ADR index and individual ADRs, legacy registers, lot architecture and ADRs, specification/checklist and clarification records. Verify upstream gate evidence matches current inputs. Inventory applicable decisions with ID, status, scope and evidence; accepted decisions constrain design, proposed ones do not. Resolve conflicts through human arbitration; never renumber existing ADRs. Use installed speckit.plan per feature. Compare existing shared modules, APIs, schemas and migration ownership before designing. Produce plan.md, research.md, data-model.md, quickstart.md and contracts/ where applicable under actual feature directory; explain N/A. Include boundaries, security/negative paths, data lifecycle, failure modes, observability, testing, migration/rollback, capacity assumptions and alternatives. Research feasibility using actual evidence; mark unrun POCs pending. Propose new ADRs in global or lot directory with context, alternatives, consequences, status PROPOSED and approval needed; never ratify. Stop affected plans for blocking decisions. Cross-check all plans for incompatible contracts, duplicated components and dependency cycles. No tasks or application code.

## Reports
Write `docs/planning-reports/lot-NN/` (validation uses feature subdirectories):
- `architecture-consistency.md`
- `shared-components.md`
- `technical-dependencies.md`
- `architecture-decisions.md`
- `planning-report.md`

Include inventory, source mapping, evidence, blockers, exact output paths, and readiness. Preserve prior evidence and unrelated scope.
