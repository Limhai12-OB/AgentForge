# Project Status

**Last updated:** 2026-12-22

## Current phase

**Phase 0: Product discovery.** The PROMPT-001 baseline was remediated in PROMPT-001.1 after the owner's Checkpoint A decisions.

Milestone status: **PARTIALLY COMPLETE**, awaiting owner review. It has **not** been accepted. One authorized item is outstanding: GitHub private vulnerability reporting is not enabled yet ([details](../discovery/DISCOVERY_REMEDIATION.md#manual-step-private-vulnerability-reporting)).

## Approved direction

- **MVP:** six skills, Claude Code and Codex integrations, and deterministic, read-only scope verification (P0).
- **Audience:** individual developers and open-source maintainers using AI coding agents in existing Git repositories.
- **Name:** AgentForge is kept. Known conflicts are documented, and the name is not legally cleared.

## What exists

- Product discovery documentation (`docs/discovery/`).
- Research references (`docs/references/`).
- Preliminary roadmap and this status page (`docs/planning/`).
- Open-source foundation files: README, LICENSE (MIT), CONTRIBUTING, CODE_OF_CONDUCT, SECURITY, CHANGELOG, `.gitignore`.

## What does not exist

- No application code, CLI, skills, agent integrations, or verification tooling.
- No releases, packages, or version tags.
- No benchmark or evaluation results.

## Pending owner input

1. Enable private vulnerability reporting (PD-022).
2. Review and accept, or reject, the discovery baseline.

Questions for PROMPT-002 and later are in [Open questions](../discovery/OPEN_QUESTIONS.md). None blocks the start of requirements engineering.

## Next milestone (not started)

**PROMPT-002: Product Requirements Engineering** (Phase 1). It starts only after the owner accepts Phase 0 and authorizes it.

## Phase tracker

| Phase | Status |
|---|---|
| 0 Product discovery | Remediated; one owner action pending; awaiting review |
| 1 Requirements engineering | Not started |
| 2 System architecture | Not started |
| 3 Engineering constitution | Not started |
| 4 Skills framework | Not started |
| 5 Claude Code and Codex integrations | Not started |
| 6 CLI foundation | Not started |
| 7 Verification engine | Not started |
| 8 Project context engine | Not started |
| 9 Research and benchmarking | Not started |
| 10 Open-source release readiness | Not started |
