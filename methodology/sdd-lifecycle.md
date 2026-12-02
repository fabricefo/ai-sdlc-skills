# SDD lifecycle v1.0

The constitution and explicitly approved requirements govern delivery. Approved ADRs constrain design; proposals do not. Resolve conflicts through human approval, never silent precedence overrides. Product and engineering foundations may proceed in parallel with lot discovery once product scope is approved; engineering approval is required before technical planning. The optional Lot 00 implements the approved engineering foundation through the same delivery gates.

| Stage | Owner | Output |
|---|---|---|
| Product | product-foundation-generator | Vision, roadmap, constitution candidate |
| Engineering | engineering-foundation-generator | Standards, ADRs, delivery policies |
| Lot | lot-foundation-generator | Requirements, architecture, feature inputs |
| Specify | feature-sdd-specify | Functional specs and checklists |
| Plan | feature-sdd-plan | Technical plans and ADR applicability |
| Tasks | feature-sdd-tasks | Tasks and proposed work packages |
| Analyze | feature-sdd-analyze | Read-only consistency findings |
| Publish | sdd-gitlab-sync | Issue mapping and sync evidence |
| Handoff | software-factory-handoff | Revision-pinned execution contract |
| Execute | External Software Factory | MR, CI evidence, implementation report |
| Validate | feature-sdd-validate | Independent acceptance evidence |
| Release | release-readiness | GO / NO_GO / CONDITIONAL_GO recommendation |

LOT and FEATURE modes apply to specification, planning, tasks, analysis and validation. Execute isolated work packages only after explicit authorization. Re-run affected downstream gates when upstream artifacts change. No automatic merge or production deployment.
