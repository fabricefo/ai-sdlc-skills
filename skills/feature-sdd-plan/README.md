# feature-sdd-plan

Generate technical plans for a lot or feature using accepted ADRs and engineering standards.

Install this directory in the agent-supported skills location. Supply the shared methodology and schemas from the complete bundle.

```text
Use feature-sdd-plan.
MODE: LOT
LOT_NUMBER: 01
PRODUCT_ROOT: current repository
METHODOLOGY_ROOT: /path/to/sdd-skills/docs/methodology
```

For individual scope add `FEATURE_ID: F001` and use `MODE: FEATURE`.

Entry: `READY_FOR_PLAN`. Exit: `READY_FOR_TASKS`. See [SKILL.md](SKILL.md). Declarative instructions; no bundled live integration or runtime guarantee.
