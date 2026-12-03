# Document templates

Every document: purpose, scope, status, sources, normative rules versus recommendations, verification, open questions and owner (TBD if unknown).

| Path under docs/engineering | Required content |
|---|---|
| engineering-standards.md | cross-cutting rules and index |
| technology-stack.md | versions, support, constraints, upgrade policy |
| repository-structure.md | modules, ownership, dependency rules |
| backend-architecture.md | boundaries, contracts, transactions, error handling |
| frontend-architecture.md | UI modules, accessibility, state, API integration |
| coding-standards.md | formatting, naming, reviews, dependency hygiene |
| testing-strategy.md | unit/integration/E2E, negative tests, evidence |
| security-standards.md | threat model, identity, authorization, secrets, data |
| observability-standards.md | telemetry, redaction, correlation, SLO proposals |
| ci-cd-strategy.md | stages, artifacts, protected environments, gates |
| local-development.md | reproducible setup, test data, configuration |
| definition-of-done.md | verifiable acceptance and delivery checks |

Under docs/delivery generate gitlab-conventions.md, branching-strategy.md, merge-request-policy.md, work-package-conventions.md, software-factory-contract.md, agent-execution-policy.md, quality-gates.md. Cover ownership, authorization, revision pinning, least privilege, isolation, retry limits, evidence and explicit merge/deploy approval. Reference methodology and schemas rather than duplicate them. ADRs: ID, status, scope, context, alternatives, decision, consequences, verification, approval evidence, supersession. Report: docs/engineering/foundation-generation-report.md; inventory, source mapping, decisions, checks, gaps, readiness and approvals.
