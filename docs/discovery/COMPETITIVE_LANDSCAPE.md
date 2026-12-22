# Competitive Landscape

Status: discovery baseline, researched 2026-12-21, with selected items re-checked on 2026-12-22 where noted. Sources are listed in [Research references](../references/RESEARCH_REFERENCES.md) and cited here as `REF-nnn`.

AgentForge does not compete with coding agents. It sits on top of them. Its real neighbors are **instruction standards**, **workflow frameworks**, and **evaluation benchmarks**. This document records what each one does, based only on sources read during discovery.

## 1. Landscape by category

| Category | Representative projects | Relationship to AgentForge |
|---|---|---|
| AI coding agents | Claude Code (REF-011), OpenAI Codex (REF-010) | **Hosts.** AgentForge runs inside them and does not replace them. |
| Instruction file standards | AGENTS.md (REF-001), CLAUDE.md (REF-005) | **Delivery surfaces.** AgentForge should write to them, not invent a rival format. |
| Reusable skill format | Agent Skills spec (REF-003), adopted by Claude Code (REF-006) and Codex (REF-009) | **Packaging format** for AgentForge skills. |
| Spec-driven development | GitHub Spec Kit (REF-020), OpenSpec (REF-023) | **Overlapping neighbors** on requirements and planning. |
| Workflow and skill frameworks | Superpowers (REF-024) | **Closest neighbor.** |
| Behavioral instruction packs | Andrej Karpathy Skills (REF-025) | **Overlapping neighbor** on behavior guidance. |
| Agent evaluation | SWE-bench and variants (REF-040 to REF-043) | **Method reference** for Phase 9 evaluation. |
| Harness and context engineering (practice) | OpenAI harness engineering post (REF-046), Anthropic context engineering post (REF-045) | **Conceptual foundation.** |

## 2. Project profiles

### 2.1 AGENTS.md

- **Source:** <https://agents.md/> (REF-001). Repository is MIT (REF-002).
- **Purpose:** An open Markdown format for guiding coding agents, which the site calls "a README for agents."
- **Relevant capabilities:** No required fields; it is plain Markdown. Nested files are supported, and "the closest AGENTS.md to the edited file wins." The site lists Codex among many supporting tools and says the format is stewarded by the Agentic AI Foundation under the Linux Foundation.
- **Limitations for AgentForge:** It has no structure, so it gives no verification, scope control, or evidence. Following it is up to the agent.
- **Lessons:** The shared, agent-independent instruction layer already exists. AgentForge should use it.
- **Differentiation:** AgentForge provides content and checks; AGENTS.md is only the place where content goes.

### 2.2 Claude Code instruction and skill mechanisms

- **Sources:** REF-005, REF-006, REF-007.
- **Relevant capabilities (from the docs):**
  - CLAUDE.md files at managed, user, and project scope. They are concatenated from the highest directory down, not overridden. `@path` imports are supported, with up to four hops. Path-scoped rules live in `.claude/rules/`.
  - Claude Code reads `AGENTS.md` when no `CLAUDE.md` is present. When both exist, it reads only `CLAUDE.md` unless `CLAUDE.md` imports `AGENTS.md`.
  - Skills live in `.claude/skills/<name>/SKILL.md` and "follow the Agent Skills open standard," with Claude-specific frontmatter extensions such as `disable-model-invocation`, `paths`, and `context: fork`.
  - Hooks such as `PreToolUse` and `Stop` can block actions through exit code 2 or a JSON decision.
- **The key statement for AgentForge (REF-005):** "Claude treats CLAUDE.md files and auto memory as context. They aren't enforced configuration. To block an action regardless of what Claude decides, use a PreToolUse hook." The docs also recommend keeping each CLAUDE.md under 200 lines.
- **Lessons:** The vendor separates advisory instructions from enforced controls. AgentForge must make the same distinction (see [Engineering philosophy §3](ENGINEERING_PHILOSOPHY.md#3-control-types)).

### 2.3 OpenAI Codex instruction mechanisms

- **Sources:** REF-008, REF-009, REF-010 (Apache-2.0).
- **Relevant capabilities:** Codex reads a global `AGENTS.md` (or `AGENTS.override.md`) from `~/.codex`. It then walks from the project root to the working directory, taking at most one file per directory. Files are concatenated from root downward. The combined size is capped by `project_doc_max_bytes`, which defaults to 32 KiB. Codex skills use `SKILL.md` with a required name and description, are loaded progressively, and are scanned from `.agents/skills` in every directory from the working directory up to the repository root (REF-009, read directly on 2026-12-22). From Codex CLI 0.176.0, the initial skill list leaves out descriptions by default, so implicit selection relies on the skill's name. Skills that share a name are not merged.
- **Limitations for AgentForge:** Instructions past the byte cap are dropped without warning. Precedence rules differ from Claude Code.
- **Lessons:** Instruction size is a hard compatibility constraint for Codex, not just a style preference. Skill names must describe their task (C-011) and avoid collisions (R-018).

### 2.4 Agent Skills specification

- **Source:** <https://agentskills.io/specification> (REF-003). Repository is Apache-2.0 (REF-004).
- **Relevant capabilities:** A skill is a directory with `SKILL.md`. Required frontmatter is `name` (at most 64 characters, lowercase and hyphens, matching the directory name) and `description` (at most 1,024 characters). Optional fields include `license`, `compatibility`, `metadata`, and the experimental `allowed-tools`. Loading is progressive: about 100 tokens of metadata, then the body (under 5,000 tokens recommended), then resources. A `skills-ref validate` reference validator exists.
- **Lessons:** One skill source can serve both Claude Code (`.claude/skills/`) and Codex (`.agents/skills/`). This is the main basis for agent-agnostic skills.

### 2.5 GitHub Spec Kit

- **Source:** <https://github.com/github/spec-kit> (REF-020). MIT.
- **Purpose:** A toolkit that gives agents structured processes such as spec-driven development, bug fixing, and idea assessment.
- **Relevant capabilities:** The `specify` CLI (Python 3.11+, uv). The workflow is `/speckit-constitution` → `-specify` → `-plan` → `-tasks` → `-implement` → `-converge`. It has a project "constitution." Claude Code integration installs to `.claude/skills/speckit-*` (REF-021). Codex integration installs to `.agents/skills/speckit-*` and is invoked with a `$` prefix (REF-022).
- **Limitations for AgentForge:** It needs a Python toolchain. The process is phase-heavy (OpenSpec's README makes this criticism; see REF-023). It focuses on going from specification to implementation rather than verifying the resulting diff.
- **Lessons:** A constitution plus phase commands is an established pattern. Generating skills for both Claude Code and Codex from one source is proven feasible.
- **Differentiation opportunity:** Proportional process and deterministic checking of the change after implementation.

### 2.6 OpenSpec

- **Source:** <https://github.com/Fission-AI/OpenSpec> (REF-023). MIT.
- **Relevant capabilities:** `/openspec-propose`, `-apply-change`, and `-archive-change`, plus optional `-verify-change`. Specs live in `openspec/specs/` and changes in `openspec/changes/`. It is distributed through npm (Node ≥ 22.20.0) and other channels. Its supported-tools doc lists Claude Code (`.claude/skills/openspec-*`) and Codex (`.agents/skills/openspec-*`, skills only, invoked as `$openspec-*`).
- **Limitations for AgentForge:** It centers on specs. Verification appears as an optional expanded-profile command; how deterministic it is was not reviewed.
- **Lessons:** Lightweight, iterative specs are positioned as a reaction to heavier processes. Proportionality is a real user concern.

### 2.7 Superpowers

- **Source:** <https://github.com/obra/superpowers> (REF-024). MIT.
- **Relevant capabilities:** A skills framework with a full development workflow: brainstorming, writing-plans, using-git-worktrees, subagent-driven-development, test-driven-development, requesting-code-review, finishing-a-development-branch, systematic-debugging, and verification-before-completion. It names Claude Code and Codex among many supported harnesses. Stated philosophy includes "Evidence over claims."
- **Limitations for AgentForge:** Based on the README, enforcement is through skills, so it is advisory. The README did not describe deterministic diff or scope verification. A deeper source review was **not** performed.
- **Lessons:** This is the closest existing product to AgentForge's skills layer. A skills-only AgentForge MVP would offer little that Superpowers does not already provide.
- **Differentiation opportunity:** Deterministic, agent-independent checks of scope and evidence; explicit governance boundaries; and a published evaluation method.

### 2.8 Andrej Karpathy Skills

- **Source:** <https://github.com/multica-ai/andrej-karpathy-skills> (REF-025).
- **Purpose:** "A single CLAUDE.md file to improve Claude Code behavior, derived from Andrej Karpathy's observations on LLM coding pitfalls." The cited original post (REF-026) was not verified.
- **Relevant capabilities:** Four principles: Think Before Coding, Simplicity First, Surgical Changes, Goal-Driven Execution. Installs as a Claude Code plugin or CLAUDE.md. Includes Cursor rules.
- **License:** The README states MIT, but no LICENSE file was found in the repository root, and the GitHub API reports no license (re-checked 2026-12-22). Its license status is **unverified. Do not reuse its text.**
- **Lessons:** A small, behavior-focused instruction set is easy to adopt. The problems it targets (wrong assumptions, overcomplication, unrelated edits) match AgentForge problems P-01 to P-04.
- **Differentiation opportunity:** Guidance alone can't confirm that it was followed.

### 2.9 SWE-bench

- **Sources:** REF-040 to REF-043. Repository is MIT.
- **Facts:** The original benchmark has 2,294 issue/PR-derived problems from 12 Python repositories (REF-040). SWE-bench Verified is a 500-task, human-screened subset. Screening removed underspecified issues and unfair tests, and the subset ships with a Docker-based harness (REF-043).
- **Limitations for AgentForge:** It measures whether a patch resolves an issue. It does not measure scope discipline, unsupported completion claims, or process overhead, which are AgentForge's main hypotheses. It is Python-centric.
- **Lessons:** Task quality and harness reproducibility dominate benchmark validity. See [Evaluation strategy](EVALUATION_STRATEGY.md).

### 2.10 Harness and context engineering (practice sources)

- **REF-046** (OpenAI, 2026-02-11) recommends a short AGENTS.md (about 100 lines) used "as a map, not a 1,000-page instruction manual." It recommends mechanical enforcement through linters and structural tests, and treating the repository as the agent's source of truth.
- **REF-045** (Anthropic, 2025-09-29) recommends the smallest set of high-signal tokens, just-in-time retrieval, compaction, and structured note-taking.
- **Lesson:** Both vendors describe the same pattern: short instructions that point to the right material, plus mechanical checks. That pattern is AgentForge's thesis.

### 2.11 Other open-source engineering harnesses

A broader survey of harnesses and agent frameworks (for example SWE-agent, OpenHands, and Aider) was **not performed** in this milestone and remains **pending**. One repository found during naming research, MohitGoyal09/AgentForge (REF-062), describes itself as a "terminal AI coding-agent harness." Its capabilities were not reviewed.

## 3. Comparative summary

Only capabilities stated in the reviewed sources are marked. "—" means not observed in the sources reviewed, which does **not** mean the capability is absent.

| Capability | AGENTS.md | Spec Kit | OpenSpec | Superpowers | Karpathy Skills | AgentForge (proposed) |
|---|---|---|---|---|---|---|
| Shared instruction format | Yes | — | — | — | — | Uses AGENTS.md |
| Reusable skills | — | Yes | Yes | Yes | Yes (one) | Yes |
| Claude Code and Codex both named | Codex | Yes | Yes | Yes | Claude Code only | Yes |
| Requirements or spec workflow | — | Yes | Yes | Yes (plans) | — | Proportional |
| Verification step in workflow | — | Converge | Verify (expanded) | Verification skill | — | Yes |
| Deterministic, agent-independent diff/scope check | — | — | — | — | — | **Proposed differentiator** |
| Explicit advisory vs. enforced distinction | — | — | — | — | — | **Proposed differentiator** |
| Published evaluation method | — | — | — | — | — | **Proposed (Phase 9)** |
| Runtime requirement | None | Python + uv | Node ≥ 22.20 | Per-harness plugin | None | To be decided (PD-021) |

## 4. Differentiation hypothesis

AgentForge should not try to beat existing frameworks at writing skills or specs. Its proposed contribution is a combination of the points below. Only the first, deterministic scope verification, was **not** described in any reviewed source; the others are matters of emphasis:

1. **Deterministic scope verification.** A check of the actual Git change against a declared task scope, independent of the agent's own claims. This is P0 (PD-014).
2. **Explicit task boundaries.** Every task states what may change and what is protected, in a form both people and tools can read.
3. **Transparent engineering evidence.** Completion reports link criteria to evidence, and every rule is labelled as advisory, deterministic, human-approval, or semantic-judgment.
4. **Risk-proportional workflows.** Lightweight by default, with more structure only as risk grows.
5. **Agent interoperability.** One shared source for Claude Code and Codex. It complements AGENTS.md, Agent Skills, and other frameworks rather than replacing them.
6. **Local-first operation.** No hosted service and no telemetry (proposed, PD-018).

A published evaluation method comes before any claim of effectiveness.

Several of these ideas also appear in other projects. AgentForge doesn't claim to be the first, only, or best engineering harness, and "not described in the reviewed sources" doesn't mean a project lacks the capability (RL-01, RL-02).

This is a **hypothesis**. It is not a validated market position (see [Assumptions](ASSUMPTIONS_AND_CONSTRAINTS.md), A-003).

## 5. Naming findings

The owner decided to keep the name AgentForge and acknowledge the conflicts below (PD-001, PD-024). The name was **not** legally cleared, and this document does not claim it is.

| Finding | Source | Concern |
|---|---|---|
| 2,031 GitHub repositories contain `agentforge` in the name | REF-060 | Low discoverability; search results will be crowded |
| DataBassGit/AgentForge (GPL-3.0, "Extensible AGI Framework", the most-starred result) | REF-061 | Established project with the same name |
| PyPI package `agentforge` exists (v0.6.6, "AI-driven task automation system"; re-checked 2026-12-22) | REF-063 | The PyPI name was unavailable on that date |
| MohitGoyal09/AgentForge describes itself as a "terminal AI coding-agent harness" | REF-062 | **Same product category.** Highest confusion risk |
| The unscoped npm name `agentforge` was not found on the registry (re-checked 2026-12-22) | REF-064 | Possibly available on that date; not reserved, and this can change at any time |
| Salesforce "Agentforce" is an AI agent platform | REF-065 | Name is similar; trademark status not researched |

What stays unresolved (R-013):

- **Trademark status:** no search was done (RL-06).
- **Discoverability:** users may find other projects first.
- **Package namespace:** not decided. Evaluate a distinct or scoped package name, or another distribution identifier, during architecture and distribution planning (PD-025). Check availability again at that point.

## Lessons and inspiration record

| AgentForge idea | Similar idea elsewhere | Relationship |
|---|---|---|
| Evidence over completion claims (EP-06) | "Evidence over claims" (REF-024) | Convergent inspiration; independently worded |
| Smallest correct solution (EP-03); explicit task boundaries (EP-05) | "Simplicity First", "Surgical Changes" (REF-025) | Convergent inspiration; independently worded |
| Engineering constitution (Phase 3) | Spec Kit "constitution" (REF-020) | Concept inspiration; the term is generic |
| Systematic Debugging and Verification skills (PD-030) | `systematic-debugging` and `verification-before-completion` skills (REF-024) | Similar names and topics; only the README was read, and no skill text was read or reused |
| Short instructions plus mechanical checks | REF-045, REF-046, REF-005 | Inspiration from published practice |

No material was adapted or copied.
