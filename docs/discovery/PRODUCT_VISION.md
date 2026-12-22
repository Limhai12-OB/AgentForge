# Product Vision

> **Forge better software with AI agents.** *(Tagline: proposed, PD-010)*

## Vision statement

AgentForge is an open-source, agent-agnostic software engineering harness. It brings structured workflows, engineering discipline, verification, and governance to AI coding agents.

It closes the gap between **code an agent produced** and **software that is professionally engineered**. It does this without asking developers to give up their preferred coding agent, language, framework, or environment.

## What AgentForge is

- **A harness, not an agent.** Claude Code and Codex remain the agents. AgentForge supplies the engineering structure around them: principles, skills, task boundaries, and checks.
- **Agent-agnostic by design.** Shared content uses open formats: AGENTS.md for instructions and Agent Skills for skills (see [Competitive landscape](COMPETITIVE_LANDSCAPE.md)). Agent-specific adapters are kept thin.
- **Built for individual developers and open-source maintainers** who use AI coding agents in existing Git repositories (PD-012).
- **Evidence-oriented.** The aim is that "done" comes with evidence a human can inspect, such as the actual diff, the checks that ran, and their results, rather than the agent's own statement.
- **Honest about its controls.** It separates guidance the agent *may* follow from checks that run *regardless* of what the agent does.
- **Developed incrementally** through milestones that the owner accepts explicitly (PD-003, PD-009).

## What AgentForge is not

- Not a coding agent, model, or model fine-tune.
- Not a hosted service, dashboard, or SaaS product (see [Product scope](PRODUCT_SCOPE.md)).
- Not an autonomous multi-agent orchestrator.
- Not a replacement for code review, CI, or human judgment.
- Not a security sandbox. Advisory instructions are not security controls, and the scope check reports changes rather than preventing them.

## Guiding priorities

In order of precedence when they conflict:

1. **Correctness:** the software does what was asked, and the evidence shows it.
2. **Security:** no unsafe execution, secret exposure, or silent trust of untrusted content.
3. **Developer ownership:** humans decide; AgentForge doesn't take over the repository.
4. **Simplicity:** the smallest mechanism that works, for AgentForge itself and for the code it helps produce.
5. **Maintainability:** changes respect the existing architecture and conventions.
6. **Controlled execution:** explicit boundaries for scope and for sensitive operations.
7. **Reproducible verification:** checks give the same result on the same input.
8. **Transparent evidence:** every claim of completion can be traced to evidence.
9. **Interoperability:** works with existing standards and tools.
10. **Extensibility:** projects can add their own rules and skills without forking.

This order is a **proposal** (PD-011) for owner review.

## Value proposition

These statements are what AgentForge **intends** to offer. None is a measured result. Each must be validated (see [Success metrics](SUCCESS_METRICS.md)).

**Why a developer would adopt it.** To spend less effort supervising and reconstructing what an agent did, and to have a "done" they can check. AgentForge doesn't ask them to change agents, languages, or workflows.

**Why instruction files alone may not be enough.**

- They are advisory. Claude Code's documentation says CLAUDE.md is "context, not enforced configuration" (REF-005).
- They are size-constrained. Codex stops adding instruction files at a byte limit (REF-008).
- They load differently in each agent (P-08).
- They can't check their own effect: nothing in an instruction file confirms the agent followed it.

**Why automated verification matters.** A deterministic check of the actual change, such as which files changed and whether the tests ran and passed, doesn't depend on the agent's self-report or on the agent remembering to check. It also gives reviewers a consistent artifact to inspect. Automated checks are limited, though: passing checks doesn't prove correctness (see R-002).

The first release includes only the scope part of this: a read-only check of changed paths against task boundaries (PD-014). Running tests and builds is deferred.

**How it could reduce engineering overhead (hypothesis).**

- Reviewers start from a scoped diff with evidence instead of reconstructing intent.
- Scope violations are caught by a tool, not by line-by-line reading.
- Process scales with the task, so small fixes stay cheap.
- One shared configuration replaces separate setups for each agent.

**How it differs from an AI coding agent.** An agent writes and runs code. AgentForge defines the boundaries, skills, and checks the agent works within, and it verifies the result. It has no model of its own.

**How it complements existing tools.**

- It uses AGENTS.md and the Agent Skills format instead of competing with them.
- It can sit alongside spec-driven frameworks such as Spec Kit and OpenSpec or skill frameworks such as Superpowers. Its proposed focus is explicit task boundaries, deterministic scope verification, and transparent evidence. The reviewed sources did not describe a deterministic, agent-independent scope check, though they were not reviewed in depth (see [Competitive landscape §4](COMPETITIVE_LANDSCAPE.md#4-differentiation-hypothesis)).
- It uses the project's existing tests, build, and CI rather than replacing them.

## Long-term direction

Across the full lifecycle (discovery, requirements, planning, implementation, debugging, testing, review, and release), AgentForge should eventually provide:

- A short engineering constitution that agents load, plus skills loaded on demand.
- Task definitions with scope and acceptance criteria that both humans and tools can read.
- Deterministic verification of the resulting change and its evidence.
- Project context discovery that respects each repository's existing conventions.
- A published, reproducible evaluation of whether any of this actually helps.

The [Capability map](PRODUCT_CAPABILITY_MAP.md) lists these capabilities and the [Roadmap](../planning/DEVELOPMENT_ROADMAP.md) sequences them. Nothing in this vision is implemented yet. See [Project status](../planning/PROJECT_STATUS.md).
