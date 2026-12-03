# Getting started

## 1. Prerequisites

You need:

- a product repository containing the SDD artefacts referenced by the selected skill;
- this methodology repository, available locally or at an immutable revision;
- Git access for revision and tracked-file verification;
- GitLab access only when issue synchronization or operational reconciliation is required;
- an independently verifiable approval before any execution dispatch.

The skills are declarative. They can be used by a compatible agent or followed as structured human workflows, but they do not install a runtime by themselves.

## 2. Configure roots

Use explicit absolute or repository-relative roots:

```text
PRODUCT_ROOT=/path/to/product-repository
METHODOLOGY_ROOT=/path/to/ai-sdlc-skills/docs/methodology
SCHEMA_ROOT=/path/to/ai-sdlc-skills/schemas
```

Do not infer these roots from an unrelated current working directory. Do not silently use the latest branch when an approved revision is required.

## 3. Choose the lifecycle stage

The common sequence is:

```text
product-foundation-generator
  → engineering-foundation-generator
  → lot-foundation-generator
  → feature-sdd-specify
  → feature-sdd-plan
  → feature-sdd-tasks
  → feature-sdd-analyze
  → sdd-gitlab-sync
  → software-factory-handoff
  → software-factory-orchestrator
  → feature-sdd-validate
  → release-readiness
```

Use only the stages needed for the current scope. Each skill must verify its own prerequisites rather than assuming that a previous command succeeded.

## 4. Read the skill contract

For the chosen skill:

1. Read `skills/<skill-name>/README.md` for installation and usage guidance.
2. Read `skills/<skill-name>/SKILL.md` for the operational workflow.
3. Load referenced files under `references/` when the skill directs you to them.
4. Supply all required input paths, identifiers, revisions and modes.
5. Stop on missing authority, stale readiness, ambiguous scope or unverifiable evidence.

## 5. Preserve the authority boundaries

- Specifications and ADRs define approved intent.
- GitLab tracks operational work.
- Execution contracts define bounded execution inputs.
- The Software Factory owns runs and attempts.
- Independent validation owns acceptance.
- Release readiness is a separate lot-level decision.

A UI label, issue state, agent statement or green pipeline does not replace the authority assigned to another boundary.

## 6. Example handoff invocation

```text
Use the software-factory-handoff skill.

MODE: FEATURE
LOT_NUMBER: 01
FEATURE_ID: F001
PRODUCT_ROOT: /path/to/product
METHODOLOGY_ROOT: /path/to/ai-sdlc-skills/docs/methodology
SCHEMA_ROOT: /path/to/ai-sdlc-skills/schemas
APPROVED_REVISION: <full approved commit SHA>
EXECUTION_APPROVAL: <scope- and revision-bound approval reference>
EXECUTION_LIMITS: <approved timeout and maximum attempts>

Prepare and validate one contract per eligible work package.
Do not implement, dispatch, merge or deploy.
Stop at READY_FOR_EXECUTION.
```

## 7. Example orchestration invocation

```text
Use the software-factory-orchestrator skill.

CONTRACT_PATH: /path/to/execution-contract.json
PRODUCT_ROOT: /path/to/product
METHODOLOGY_ROOT: /path/to/ai-sdlc-skills/docs/methodology
SCHEMA_ROOT: /path/to/ai-sdlc-skills/schemas
DISPATCH_AUTHORIZATION: <independently verified authorization>
EXECUTOR_PROFILE: <compatible approved profile>

Verify the contract, approval, revision, dependencies, claim and budgets.
Build the revision-pinned context manifest and coordinate a bounded run.
Do not merge, deploy, expand scope or self-validate.
Stop at READY_FOR_VALIDATION or a terminal failure/blocker.
```

The orchestration skill documents a reference workflow. A real runtime must provide deterministic policy, claim, isolation, credential, event and evidence services.
