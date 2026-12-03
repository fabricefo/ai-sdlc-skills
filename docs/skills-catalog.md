# Skills catalogue

## End-to-end sequence

| Skill | Primary input | Primary output | Successful gate | Explicit boundary |
|---|---|---|---|---|
| `product-foundation-generator` | Product intent and constraints | Product foundation artefacts | Foundation ready | Does not create feature implementation plans |
| `engineering-foundation-generator` | Product foundation and engineering context | Constitution, standards and ADR governance | Engineering foundation ready | Does not approve feature-specific architecture |
| `lot-foundation-generator` | Approved product and engineering foundations | Delivery increment definition | Lot foundation ready | Does not implement features |
| `feature-sdd-specify` | Feature intent and lot context | Functional specification | Specification ready | Does not produce the technical plan |
| `feature-sdd-plan` | Approved specification and applicable ADRs | Technical implementation plan | Plan ready | Does not decompose or execute implementation |
| `feature-sdd-tasks` | Approved specification and plan | Tasks and work packages | Tasks ready | Does not publish issues or dispatch work |
| `feature-sdd-analyze` | Specification, plan, tasks and governance | Consistency findings and readiness report | Analysis approved | Does not repair unapproved ambiguity silently |
| `sdd-gitlab-sync` | Approved work packages | Verified issue mapping and synchronization report | Published | Does not make GitLab the design authority |
| `software-factory-handoff` | Published mapping, approved context and execution approval | Revision-pinned execution contracts | Ready for execution | Does not dispatch, implement, merge or deploy |
| `software-factory-orchestrator` | Valid authorized contract and runtime services | Run, attempts, context manifest and execution evidence | Ready for validation | Does not expand scope, merge, deploy or self-validate |
| `feature-sdd-validate` | Implementation revision and evidence | Independent validation report | Validated | Does not accept Factory status as proof by itself |
| `release-readiness` | Lot scope and feature validation outcomes | Release readiness report | Ready for release | Does not perform the release or deployment |

## Foundation skills

Foundation skills create durable inputs shared by later features. They should change less frequently than feature artefacts and should preserve superseded decisions rather than rewriting history.

- [`product-foundation-generator`](../skills/product-foundation-generator/)
- [`engineering-foundation-generator`](../skills/engineering-foundation-generator/)
- [`lot-foundation-generator`](../skills/lot-foundation-generator/)

## Feature SDD skills

These skills move one feature from functional intent to an analyzed, executable decomposition.

- [`feature-sdd-specify`](../skills/feature-sdd-specify/)
- [`feature-sdd-plan`](../skills/feature-sdd-plan/)
- [`feature-sdd-tasks`](../skills/feature-sdd-tasks/)
- [`feature-sdd-analyze`](../skills/feature-sdd-analyze/)

## Delivery boundary skills

These skills connect approved design artefacts to operational systems without collapsing authority boundaries.

- [`sdd-gitlab-sync`](../skills/sdd-gitlab-sync/)
- [`software-factory-handoff`](../skills/software-factory-handoff/)
- [`software-factory-orchestrator`](../skills/software-factory-orchestrator/)

## Assurance skills

These skills inspect actual evidence after execution and before release.

- [`feature-sdd-validate`](../skills/feature-sdd-validate/)
- [`release-readiness`](../skills/release-readiness/)

## Integration rule

A downstream skill may consume an upstream report, but it must re-check the facts that are security- or correctness-sensitive at the point of use. Examples include the Git revision, tracked-file existence, approval validity, dependency completion, evidence digest and validation scope.
