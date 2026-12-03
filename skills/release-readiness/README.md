# release-readiness

Assess integrated lot readiness and recommend release without deploying.

Install this directory in the agent-supported skills location. Supply the shared methodology and schemas from the complete bundle.

```text
Use release-readiness.
MODE: LOT
LOT_NUMBER: 01
PRODUCT_ROOT: current repository
METHODOLOGY_ROOT: /path/to/sdd-skills/docs/methodology
```

Release assessment is lot-scoped.

Entry: `VALIDATED`. Exit: `READY_FOR_RELEASE`. See [SKILL.md](SKILL.md). Declarative instructions; no bundled live integration or runtime guarantee.
