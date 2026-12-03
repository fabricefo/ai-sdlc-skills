# sdd-gitlab-sync

Publish approved work packages to GitLab with explicit approval and idempotent reconciliation.

Install this directory in the agent-supported skills location. Supply the shared methodology and schemas from the complete bundle.

```text
Use sdd-gitlab-sync.
MODE: LOT
LOT_NUMBER: 01
PRODUCT_ROOT: current repository
METHODOLOGY_ROOT: /path/to/sdd-skills/docs/methodology
```

For individual scope add `FEATURE_ID: F001` and use `MODE: FEATURE`.

Entry: `READY_FOR_IMPLEMENT`. Exit: `PUBLISHED`. See [SKILL.md](SKILL.md). Declarative instructions; no bundled live integration or runtime guarantee.
