---
name: feature-sdd-specify
description: Generate independent functional specifications with GitHub Spec Kit for an entire lot or one feature. Use for batch specify, individual feature specification, clarification registers, requirements checklists, traceability and specification consistency. Stop before technical planning.
metadata:
  version: '2.0.0'
---

# Spec Kit — Functional Specification Generation

Act as a senior business analyst, product owner and software architect experienced in GitHub Spec Kit.

## 1. Mission and input selection

Generate actual independent functional specifications from existing feature inputs. Accept `LOT_NUMBER`, `FEATURE_ID`, optional `MODE` (LOT or FEATURE), `EXPECTED_SCOPE`, `EXPECTED_COUNT`, and approved `CLARIFICATION_ANSWERS`.

- LOT: lot number required, feature ID absent; generate all eligible features in that lot.
- FEATURE: feature ID required; lot number optional if a unique source input can be located. Generate only that feature, not its dependencies.
- Infer mode from the presence of FEATURE_ID when MODE is omitted. Normalize lot numbers to two digits and resolve feature IDs against source metadata, not generated directory numbers. Ask only when selection is ambiguous or parameters conflict. Never silently broaden scope.
- Expected scope/count are optional assertions, not a feature-generation quota. Report discrepancies and block affected ambiguous work rather than inventing missing inputs.
- Resume using existing artifacts and approved clarification answers; do not overwrite existing specifications without explicit authorization.

## 2. Mandatory context

Inspect repository and installed Spec Kit commands, templates, scripts and conventions. Read [workflow](references/workflow.md) for the exact context inventory and execution procedure. The constitution is authoritative; approved requirements and decisions take precedence over proposals. Report conflicts instead of silently choosing. Never modify the constitution or source requirements.

## 3. Discovery and preparation

Inventory all inputs in the selected lot, even in FEATURE mode. Identify stable IDs, objectives, dependencies, scope boundaries, existing specs and branches. Detect missing inputs, duplicates, contradictions and unresolved decisions. Establish dependency-aware order and record a resumable execution plan. In FEATURE mode inspect dependencies for context only. Read [repository safety](references/repository-safety.md) before invoking any script that writes or switches branches.

## 4. Specification generation

For each selected eligible feature, execute the installed `/speckit.specify` workflow independently, or its equivalent if direct invocation is unavailable. Use its own input as primary scope. Generate one `spec.md` and requirements checklist using installed templates. Include all content in [quality](references/quality.md). Keep specifications technology-independent except approved constraints. Do not invent business decisions or introduce future-lot scope.

## 5. Clarification policy

Use installed clarification conventions. Explicitly document non-critical assumptions; record material questions on security, authorization, privacy, ownership, scope or significant behavior. Consolidate shared questions at lot level. Do not silently answer them. Continue independent work. Apply only explicitly approved answers with provenance and permission to edit affected existing specs. Mark unresolved features NEEDS_CLARIFICATION; stop before planning.

## 6. Quality validation

Read [quality](references/quality.md). Validate each specification against source inputs, constitution, installed template and requirements checklist. Perform cross-feature review for LOT mode; in FEATURE mode review relevant existing specs and record partial coverage. Record evidence and unresolved issues; never mark unverified checks passed.

## 7. Repository and execution safety

Follow [repository safety](references/repository-safety.md). Preserve existing specs and unrelated changes. Maintain source ID to actual directory/branch mapping. Keep outputs together in the final working tree when safely supported, otherwise report exact branches and integration status. Never perform destructive Git operations, commit, push or merge without explicit approval. Disclose workflow fallback and missing capabilities.

## 8. Expected deliverables

Produce `spec.md` and `checklists/requirements.md` per selected eligible feature (or installed equivalent). Create or update six lot reports defined in [reports](references/reports.md): index, dependency matrix, requirements traceability, clarification register, consistency report and generation report. In FEATURE mode preserve unrelated report entries. Use GENERATED, NEEDS_CLARIFICATION, READY_FOR_PLAN, BLOCKED, ALREADY_EXISTS with evidence. Readiness is not human approval or permission to plan.

## 9. Execution constraints

Execute the complete selected scope, not merely a proposal. Process eligible features sequentially in dependency order; continue independent features when another is blocked. Write generated documentation in English. Do not run `/speckit.plan`, `/speckit.tasks`, `/speckit.analyze` or `/speckit.implement`. Do not generate application code, migrations, implementation API contracts or deployment infrastructure. Verify actual files and checks before claiming success. If filesystem access is unavailable, report the limitation and provide proposed contents only. Start with repository discovery and finish with actual paths, statuses, blockers, assumptions and next human decisions.

## Shared methodology integration
When installed with the complete SDD library, resolve METHODOLOGY_ROOT and read lifecycle, artifact contracts, quality gates, status model and traceability model. Record gate evidence and input revisions; distinguish readiness from approval. Preserve existing ADR identifiers and index legacy registers. Report missing shared context; do not claim integrated readiness without it. Do not expand this skill beyond its original phase.
