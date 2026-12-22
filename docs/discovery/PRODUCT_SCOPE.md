# Product Scope

This document sets the boundary of the **product** as a whole for the foreseeable future. The boundary of the **first release** is in [MVP definition](MVP_DEFINITION.md).

## In scope (product direction)

- Engineering principles and an engineering constitution for AI coding agents.
- Reusable engineering skills in an open, portable format.
- Integrations with Claude Code and OpenAI Codex (PD-004), designed so other agents can be added later.
- Task definition, scope, acceptance criteria, and completion reporting.
- Local, deterministic verification of repository changes and evidence. Read-only scope verification is in the first release (PD-014); build and test orchestration is deferred.
- Project context discovery that respects existing conventions.
- A reproducible evaluation method and, later, benchmark tasks.
- Documentation for installation, usage, and contribution.

## Operating constraints (proposed, PD-018)

- **Local-first:** runs in the developer's environment against their repository.
- **No telemetry:** collects nothing and sends nothing.
- **No required external services:** works offline apart from what the coding agent itself needs.
- **No modification of the model:** AgentForge works only through the agent's public extension points.
- **Owner-controlled:** project rules always take precedence over AgentForge defaults.

## Out of scope

The following are excluded. Any exception needs written justification and owner approval (PD-027).

| Item | Reason |
|---|---|
| Cloud dashboards | Not needed by the primary users; adds hosting and security burden |
| Hosted agent execution | AgentForge is a harness, not an agent platform |
| User authentication | No hosted component exists to authenticate to |
| Billing | Open-source, local tool |
| Multi-tenant infrastructure | No hosted component |
| Custom LLM training or fine-tuning | Contradicts the research question (improve reliability *without* changing the model) |
| Autonomous multi-agent orchestration | High complexity; existing agents already provide subagents |
| Vector databases or embedding-based retrieval | Not justified by any current requirement; file-based context is enough for now |
| Enterprise administration (central policy servers, SSO) | Target audience is individuals and maintainers (PD-012) |
| Complex plugin marketplaces | Distribution can use existing agent plugin mechanisms if needed |
| Replacing CI/CD, linters, or test frameworks | AgentForge calls the project's tools; it does not replace them |
| OS-level sandboxing or blocking of file writes | Provided by agents and platforms, not by AgentForge. The scope check detects changes; it does not prevent them |
| Telemetry or usage analytics | Privacy principle (EP-07) |

## Scope management rule

New capability proposals are added to the [Capability map](PRODUCT_CAPABILITY_MAP.md) with a priority. They enter a milestone only through the [Decision register](PRODUCT_DECISION_REGISTER.md) with owner approval. This applies the project's own EP-05 (explicit boundaries) to itself.
