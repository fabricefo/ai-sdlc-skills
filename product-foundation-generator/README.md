# Product Foundation Generator v1.0
Declarative Agent Skill for product-level specification-driven development. Install the entire `product-foundation-generator` directory in the skill location supported by your coding agent (for example `.agents/skills/` or `.claude/skills/`, depending on the agent/version). Requires repository read/write access for file generation; Git and Spec Kit are used only when available. No bundled executable scripts.

## Start a product
```text
Use the product-foundation-generator skill.
MODE: INIT
PRODUCT_NAME: Enterprise AI Platform
PRODUCT_DESCRIPTION: Internal platform for governed chat with LLMs and agents through LiteLLM. Progressively add MCP/tools/skills, knowledge connectors, agent builder and workflow builder.
BUSINESS_CONSTRAINTS: Single enterprise; Entra ID admission; group-based AI permissions.
TECHNICAL_CONSTRAINTS: Azure; Angular, Spring Boot and PostgreSQL preferred; LiteLLM is the exclusive LLM gateway.
Generate the product foundation. Keep the constitution as a candidate pending approval.
```

## Review or resume
```text
Use the product-foundation-generator skill.
MODE: REVIEW
Review the existing product foundation and incorporate these approved answers: [answers].
Preserve approved documents and propose any necessary amendments. Update readiness and clarification reports.
```

## Ratify
After reviewing the candidate, explicitly authorize ratification of the exact reviewed version and ask the agent to follow the installed Spec Kit constitution workflow. Review resulting changes. The skill does not automatically ratify or launch subsequent phases.

## Handoff
Product foundation → human approval → lot-foundation-generator → feature-sdd-specify → technical planning. The first two skills and batch orchestration are project conventions, not native Spec Kit commands. Runtime compatibility depends on the agent and installed Spec Kit version.
