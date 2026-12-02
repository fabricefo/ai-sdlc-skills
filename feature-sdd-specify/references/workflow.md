# Discovery and specification workflow

## Context inventory

Read these project documents when present, resolving equivalent paths from repository conventions:

- `.specify/memory/constitution.md` (required)
- `docs/product-vision.md`
- `docs/product-roadmap.md`
- `docs/domain-glossary.md`
- `docs/architecture/architecture-overview.md`
- `docs/architecture/security-model.md`
- `docs/architecture/litellm-integration.md`
- `docs/architecture/observability.md`
- `docs/adr/decisions.md`
- `docs/requirements/lot-NN-*.md` (selected lot; lot 01 uses `lot-01-mvp.md`)
- `docs/architecture/lot-NN-*.md` and `docs/adr/lot-NN-decisions.md` when available
- All Markdown feature inputs in `docs/speckit-inputs/lot-NN/`
- Existing approved specifications relevant to the selected scope, including previous lots.

Missing constitution or selected feature input blocks generation. Report missing context; block affected work if it prevents reliable specification. AI-specific documents are required context when applicable, not mandatory files for unrelated projects. Do not invent missing documents or approvals. Resolve multiple matching lot documents by metadata or ask if ambiguous.

## Preparation

1. Inspect installed command definitions and templates, scripts and repository conventions; identify supported invocation and side effects.
2. Inventory source IDs, paths, objectives, scope, dependencies and approval status. Compare optional expected scope/count to actual inventory. Detect duplicate IDs and missing inputs.
3. Inspect existing specifications, actual branches and worktree state. Map source IDs independently of generated directory numbering.
4. Construct dependency graph; order selected features topologically with stable source ID as tie-breaker. Flag cycles and missing prerequisites. A dependency on future implementation does not itself block specification if its functional contract is known; unresolved prerequisite requirements block only affected work.
5. Record selection, processing order and progress in the generation report. In FEATURE mode do not generate or modify other features.

## Per-feature execution

Follow the installed specify workflow for one feature at a time. Use native invocation only when supported by the host; slash commands are not shell commands. Otherwise follow installed instructions/templates and safe scripts equivalently; record fallback. If required templates are missing, report blocker rather than claiming Spec Kit compliance. Keep installed mandatory sections and add needed content within compatible sections. Use the source input as primary scope; distinguish confirmed, derived and proposed requirements. Record traceability. Run or emulate clarification and requirements-only checklist workflows as supported, never downstream analysis. Use installed clarification markers; if marker limits apply, retain all remaining questions in the register. Never fabricate answers. Persist progress after each feature and verify actual outputs before proceeding.

## Resume

Re-inventory actual files, not just previous report claims. Inspect existing specs and report differences without overwriting unless explicitly authorized. Apply approved answers only to selected authorized drafts; record source and impact on other features without editing them in FEATURE mode. Recheck affected requirements and reports. Do not imply lot-wide readiness from partial coverage.
