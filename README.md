# AgentForge

> Forge better software with AI agents. *(Proposed tagline)*

AgentForge is an open-source, agent-agnostic **AI software engineering harness**. It aims to bring structured workflows, engineering discipline, verification, and governance to AI coding agents such as Claude Code and OpenAI Codex, without replacing them.

> **Status: product discovery.** AgentForge has no usable software yet. This repository currently holds the product discovery and planning documentation. Every capability described below is **planned**, not implemented.

## The problem

AI coding agents produce code quickly, but making that output dependable still relies on close human supervision. Agents may:

- make assumptions instead of asking
- expand scope or edit unrelated code
- add unnecessary complexity
- declare tasks complete without evidence

Their instruction files (such as `AGENTS.md` and `CLAUDE.md`) are advisory. They guide behavior but don't enforce it.

See the [Problem statement](docs/discovery/PROBLEM_STATEMENT.md).

## Vision

AgentForge is meant to be a **harness, not an agent**. It supplies the engineering structure around the agent you already use:

- principles
- reusable skills
- explicit task boundaries
- deterministic checks that produce evidence a human can inspect

Process should scale with risk, so a typo fix stays cheap and an architecture migration gets real scrutiny.

See the [Product vision](docs/discovery/PRODUCT_VISION.md).

## Intended capabilities (planned)

- **Engineering principles:** a compact constitution for coding agents.
- **Skills:** reusable workflows for discovery, requirements, planning, implementation, debugging, and review, in the open Agent Skills format.
- **Agent integrations:** one shared source for Claude Code and Codex.
- **Workflow:** task scope, acceptance criteria, and evidence-based completion reports.
- **Verification:** deterministic checks of the actual change, such as files changed outside the approved scope (first-release inclusion is under owner review).
- **Governance:** clear human approval boundaries. Every rule is labelled as advisory or enforced.
- **Evaluation:** a reproducible method for testing whether any of this improves agent reliability.

See the [Capability map](docs/discovery/PRODUCT_CAPABILITY_MAP.md) and the [proposed MVP](docs/discovery/MVP_DEFINITION.md).

## Supported agent targets (planned)

| Agent | Status |
|---|---|
| Claude Code | Planned initial integration |
| OpenAI Codex | Planned initial integration |

## Roadmap

Discovery → Requirements → Architecture → Engineering constitution → Skills → Claude Code and Codex integrations → CLI → Verification engine → Project context → Research and benchmarking → Release readiness.

No dates are committed. See the [Development roadmap](docs/planning/DEVELOPMENT_ROADMAP.md) and the [Project status](docs/planning/PROJECT_STATUS.md).

## Documentation

- [Documentation index](docs/README.md)
- [Competitive landscape](docs/discovery/COMPETITIVE_LANDSCAPE.md)
- [Engineering philosophy (preliminary)](docs/discovery/ENGINEERING_PHILOSOPHY.md)
- [Decision register](docs/discovery/PRODUCT_DECISION_REGISTER.md)
- [Open questions](docs/discovery/OPEN_QUESTIONS.md)

## Contributing

AgentForge is at an early stage, and feedback on the discovery documents is the most useful contribution right now. See [CONTRIBUTING.md](CONTRIBUTING.md), the [Code of Conduct](CODE_OF_CONDUCT.md), and the [Security policy](SECURITY.md).

## License

[MIT](LICENSE)

## Acknowledgments

AgentForge's discovery work draws on publicly documented ideas from the wider ecosystem, including:

- [AGENTS.md](https://agents.md/)
- the [Agent Skills specification](https://agentskills.io/specification)
- [GitHub Spec Kit](https://github.com/github/spec-kit)
- [OpenSpec](https://github.com/Fission-AI/OpenSpec)
- [Superpowers](https://github.com/obra/superpowers)
- [Andrej Karpathy Skills](https://github.com/multica-ai/andrej-karpathy-skills)
- [SWE-bench](https://github.com/SWE-bench/SWE-bench)
- published engineering guidance from Anthropic and OpenAI

No third-party code or text is included. See [Research references](docs/references/RESEARCH_REFERENCES.md). AgentForge is an independent project and is not affiliated with or endorsed by any of these projects or companies.
