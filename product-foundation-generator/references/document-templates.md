# Output contracts
Use English Markdown and existing naming conventions. Each document includes status, version, sources and open questions as applicable. Use concise, evidence-based content, not empty boilerplate.

## docs/product-vision.md
Product summary; problem and context; personas/stakeholders; value proposition; objectives (OBJ IDs); success measures (baseline, target, measurement method, owner; unknowns TBD); capabilities (CAP IDs); scope and exclusions; constraints; assumptions; risks; dependencies; questions. Link capabilities to objectives.

## docs/product-roadmap.md
Roadmap status and prioritization rationale; lot table (stable ID, title, outcome, capabilities, dependencies, scope/exclusions, entry/exit criteria, risks, readiness); dependency graph; cross-cutting concerns; deferred capabilities; milestones only if evidenced. No feature decomposition. Check cycles and missing dependencies.

## docs/domain-glossary.md
Term, definition, synonyms to avoid, domain context, source/status. Distinguish business concepts from technical components.

## docs/architecture/architecture-overview.md
Drivers; system context; logical components and responsibilities; ownership and integration boundaries; data flows; deployment constraints; evolution by lot; alternatives; risks and ADR links. Include a context diagram if useful. No implementation design.

## docs/architecture/security-model.md
Identity and admission; authorization and privilege boundaries; data classification/ownership; trust boundaries; secrets; audit/privacy; retention; threat scenarios; operational responsibilities; unresolved policies. Mark unapproved controls as proposed; do not claim regulatory compliance.

## docs/adr/decisions.md
Stable ADR ID, title, status (ACCEPTED, PROPOSED, EXPERIMENT_REQUIRED, DEFERRED, REJECTED, SUPERSEDED), evidence, context, options, decision/rationale, consequences, validation criteria and dependencies. ACCEPTED requires explicit evidence.

## docs/speckit-inputs/constitution-input.md
Standalone input for installed constitution workflow: product context, approved constraints, proposed enduring principles, enforcement evidence, governance, amendment rules and unresolved choices. Distinguish proposed principles from approved ones.

## Constitution candidate
Default docs/product-foundation/constitution-candidate.md; use installed template if present. Include named principles with normative MUST/SHOULD wording, rationale, compliance evidence, exception and amendment rules, version and ratification status. Do not set fictitious ratification dates. Only after explicit approval create/update .specify/memory/constitution.md using installed conventions. Preserve existing approved constitution until then.

## README.md
Product purpose, document index, SDD workflow, current readiness, links to vision, roadmap and constitution (label candidate accurately). Preserve existing setup instructions; propose edits if protected.

## docs/product-foundation/clarification-register.md
Q ID, question, source, impact, affected lots/documents, options, recommendation, decision owner, status, approved answer and evidence. Keep historical answers.

## docs/product-foundation/foundation-generation-report.md
Input inventory, created/updated/proposed paths, baseline status, objective-to-capability-to-lot traceability, decision inventory, questions, checks and evidence, blockers, per-lot readiness, next steps. Report actual results only.
