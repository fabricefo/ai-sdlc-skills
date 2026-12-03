# Invocation example

Use the lot-foundation-generator skill to generate the documentation foundation for the following lot.

LOT_NUMBER: 02

LOT_NAME: MCP, Tools & Skills Management

LOT_DESCRIPTION: Extend the enterprise AI platform with centralized registration, discovery, governance and secure execution of MCP servers and tools, plus reusable skill lifecycle and access management. Authorized users can use approved tools and skills in chat; future agents and workflows can reuse these capabilities.

BUSINESS_CONSTRAINTS: Group-based AI resource grants, default deny, sensitive execution audit, centralized administration.

TECHNICAL_CONSTRAINTS: Reuse Angular, Spring Boot, PostgreSQL, Azure and Entra ID. All LLM calls go through LiteLLM. Evaluate LiteLLM MCP and Spring AI without assuming either is selected for tool execution.

EXPLICIT_EXCLUSIONS: RAG, knowledge connectors, agent builder, workflow builder, arbitrary untrusted code execution.

ADDITIONAL_CONTEXT: Extend Lot 01. Reuse identity, groups, roles, catalog, audit and chat. Preserve future runtime independence.

The example is illustrative, not an instruction to regenerate existing Lot 02 files.
