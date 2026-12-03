# Repository structure

## Layout

```text
ai-sdlc-skills/
├── README.md
├── skills/
│   └── <skill-name>/
│       ├── SKILL.md
│       ├── README.md
│       └── references/
├── docs/
│   ├── methodology/
│   └── software-factory/
├── schemas/
└── examples/
```

## Ownership rules

### `skills/`

Contains declarative workflows. Each skill owns one strong responsibility and must state:

- when it applies;
- required inputs and upstream gates;
- outputs and terminal statuses;
- forbidden actions and authority boundaries;
- validation and reporting requirements.

Skills may explain and resolve context, but deterministic tooling should enforce revisions, schemas, approvals, claims, policies, budgets and runtime isolation.

### `docs/`

Contains cross-skill guidance and target architecture. Documents must clearly distinguish current contracts from proposed capabilities.

- `docs/methodology/` defines shared lifecycle, status, traceability, quality and integration conventions.
- `docs/software-factory/` defines the governed design-to-execution boundary and future operational platform.

### `schemas/`

Contains versioned machine-readable exchange contracts. Schema changes require compatibility analysis and explicit versioning. Structural validation never replaces semantic or authorization checks.

### `examples/`

Contains illustrative artefacts. Placeholder approvals, commits and limits must remain visibly non-operational and must never be treated as authorization.

## Path conventions

Use these roots in examples and automation:

```text
METHODOLOGY_ROOT=<repository>/docs/methodology
SCHEMA_ROOT=<repository>/schemas
SKILLS_ROOT=<repository>/skills
```

References from a product repository should point to an immutable version of this methodology when reproducibility matters.

## Change rules

- Preserve stable artefact and task identifiers.
- Use Git moves for structural reorganizations so history remains readable.
- Update relative links and installation commands when files move.
- Keep provider-specific adapters outside core domain semantics.
- Do not place secrets, tokens or live credentials in skills, examples, contracts or documentation.
- Do not present architecture proposals as implemented functionality.
