# software-factory-handoff

Prepare immutable execution contracts for an external Software Factory without running it.

Install this directory in the agent-supported skills location. Supply the shared methodology and schemas from the complete bundle.

```text
Use software-factory-handoff.
MODE: LOT
LOT_NUMBER: 01
PRODUCT_ROOT: current repository
METHODOLOGY_ROOT: /path/to/sdd-skills/docs/methodology
```

For individual scope add `FEATURE_ID: F001` and use `MODE: FEATURE`.

Entry: `PUBLISHED`. Exit: `READY_FOR_EXECUTION`. See [SKILL.md](SKILL.md). Declarative instructions; no bundled live integration or runtime guarantee.
