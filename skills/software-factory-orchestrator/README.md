# software-factory-orchestrator

Consume separately authorized execution contracts and coordinate bounded Software Factory execution from `READY_FOR_EXECUTION` to `READY_FOR_VALIDATION`.

This skill is a **declarative reference workflow, not an implemented runtime**. It does not bundle a scheduler, policy engine, executor, event journal, evidence registry, GitLab client or deployment integration. A real implementation must enforce authorization, claims, isolation, budgets and evidence checks in trusted deterministic services outside the agent prompt.

Install this directory in the agent-supported skills location. Supply the shared methodology, schemas and configured Factory adapters from the complete bundle.

```text
Use software-factory-orchestrator.
PRODUCT_ROOT: current repository
METHODOLOGY_ROOT: /path/to/ai-sdlc-skills/docs/methodology
SCHEMA_ROOT: /path/to/ai-sdlc-skills/schemas
EXECUTION_CONTRACT: /trusted/path/to/F001-WP001.json
DISPATCH_AUTHORIZATION: [Actual authorization bound to contract digest, scope and revision]
POLICY_BUNDLE: [Trusted versioned policy reference]
```

The orchestrator verifies the contract, approval, immutable revision, dependencies, claim, policy and budgets; assembles a revision-pinned context manifest; selects compatible agent and executor profiles; creates a run and attempts; monitors events; and reconciles the result and evidence. It never directly merges, deploys or validates the implementation.

Entry: `READY_FOR_EXECUTION` plus separate dispatch authorization. Exit: `READY_FOR_VALIDATION`. See [SKILL.md](SKILL.md), the detailed [workflow](references/workflow.md) and [quality checklist](references/quality.md).

Repository references: [execution contract schema](../../schemas/execution-contract.schema.json), [Software Factory integration](../../docs/methodology/software-factory-integration.md), [logical architecture](../../docs/software-factory/agent-console/logical-architecture.md) and [event model](../../docs/software-factory/agent-console/event-model.md).