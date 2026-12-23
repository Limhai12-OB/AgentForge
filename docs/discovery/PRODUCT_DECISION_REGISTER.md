# Product Decision Register

**Statuses:** APPROVED · PROPOSED · OPEN · DEFERRED · SUPERSEDED.
Only decisions the project owner has explicitly approved are marked **APPROVED**.

**Approval references:**

- **Brief:** the owner's PROMPT-001 brief, Section 2 (PD-001 to PD-009).
- **Checkpoint A (A1 to A8):** the owner's decisions in PROMPT-001.1, Section 3, recorded 2026-12-22.

## Checkpoint A changes

| Ref | Decision | Previous status | Updated status |
|---|---|---|---|
| A1 | PD-001, PD-007 (reaffirmed); PD-024 | APPROVED; OPEN | APPROVED; APPROVED |
| A2 | PD-013; PD-014 | PROPOSED; OPEN | APPROVED (amended); APPROVED |
| A3 | PD-012 | PROPOSED | APPROVED |
| A4 | PD-020 | PROPOSED | APPROVED |
| A5 | PD-030 | New (was Q-005) | APPROVED |
| A6 | PD-022 | PROPOSED | APPROVED (enabled; verified 2026-12-23) |
| A7 | PD-031 | New | APPROVED |
| A8 | PD-032 | New (was Q-012) | APPROVED |

All other decisions keep their earlier status. In particular, the programming language, runtime, CLI framework, package manager, package namespace, architecture, distribution mechanism, detailed verification semantics, final tier definitions, and benchmark implementation are **not** approved.

## Summary

| ID | Topic | Status |
|---|---|---|
| PD-001 | Project name | APPROVED |
| PD-002 | Product category | APPROVED |
| PD-003 | Product direction | APPROVED |
| PD-004 | Initial agent integrations | APPROVED |
| PD-005 | Open-source license | APPROVED |
| PD-006 | Repository owner | APPROVED |
| PD-007 | Repository name | APPROVED |
| PD-008 | Repository visibility | APPROVED |
| PD-009 | Development methodology | APPROVED |
| PD-010 | Tagline | PROPOSED |
| PD-011 | Guiding priority order | PROPOSED |
| PD-012 | Initial target audience | APPROVED |
| PD-013 | Skills-plus-verification MVP | APPROVED |
| PD-014 | Deterministic, read-only scope verification in MVP (P0) | APPROVED |
| PD-015 | Adopt AGENTS.md and Agent Skills formats | PROPOSED |
| PD-016 | Preliminary engineering philosophy | PROPOSED |
| PD-017 | Proportional process tiers | PROPOSED |
| PD-018 | Local-first, no telemetry, no required services | PROPOSED |
| PD-019 | Complement, don't replace, existing frameworks | PROPOSED |
| PD-020 | Copyright holder in LICENSE | APPROVED |
| PD-021 | Implementation runtime and language | OPEN |
| PD-022 | Vulnerability reporting channel | APPROVED |
| PD-023 | Code of conduct approach | PROPOSED |
| PD-024 | Response to naming conflicts | APPROVED |
| PD-025 | Distribution channel | DEFERRED |
| PD-026 | Benchmark execution | DEFERRED |
| PD-027 | Out-of-scope list | PROPOSED |
| PD-028 | Preliminary roadmap | PROPOSED |
| PD-029 | Agent instruction files for this repository | DEFERRED |
| PD-030 | Initial skill portfolio | APPROVED |
| PD-031 | Git metadata privacy | APPROVED |
| PD-032 | Publishing the discovery baseline | APPROVED |

---

## Decisions approved in the brief

### PD-001: Project name

- **Description:** The project is named **AgentForge**.
- **Status:** APPROVED
- **Options considered:** Owner decision. Not re-evaluated.
- **Rationale:** Owner decision.
- **Consequences:** Naming conflicts exist (R-013). Handling them is PD-024. The name stays unchanged unless the owner approves otherwise. Reaffirmed at Checkpoint A (A1).
- **Dependencies:** None.
- **Approval requirement:** Any change needs explicit owner approval.

### PD-002: Product category

- **Description:** AI Software Engineering Harness.
- **Status:** APPROVED · **Options considered:** Owner decision. · **Rationale:** Owner decision.
- **Consequences:** AgentForge is positioned as a harness around agents, not as an agent ([Product vision](PRODUCT_VISION.md)).
- **Dependencies:** None. · **Approval requirement:** Change needs owner approval.

### PD-003: Product direction

- **Description:** A complete engineering harness, developed incrementally.
- **Status:** APPROVED · **Options considered:** Owner decision. · **Rationale:** Owner decision.
- **Consequences:** The full lifecycle is the long-term scope. Each release is deliberately small ([MVP](MVP_DEFINITION.md)).
- **Dependencies:** PD-009. · **Approval requirement:** Change needs owner approval.

### PD-004: Initial agent integrations

- **Description:** Claude Code and OpenAI Codex.
- **Status:** APPROVED · **Options considered:** Owner decision. · **Rationale:** Owner decision.
- **Consequences:** P0 integrations are CAP-AI-01 and CAP-AI-02. Other agents are P2.
- **Dependencies:** None. · **Approval requirement:** Change needs owner approval.

### PD-005: Open-source license

- **Description:** MIT License.
- **Status:** APPROVED · **Options considered:** Owner decision. · **Rationale:** Owner decision.
- **Consequences:** `LICENSE` contains the standard MIT text. The copyright holder is PD-020.
- **Dependencies:** PD-020. · **Approval requirement:** Change needs owner approval.

### PD-006: Repository owner

- **Description:** `Limhai12-OB`.
- **Status:** APPROVED · **Options considered:** Owner decision. · **Rationale:** Owner decision.
- **Consequences:** The remote is `git@github.com:Limhai12-OB/AgentForge.git` (verified locally).
- **Dependencies:** None. · **Approval requirement:** Change needs owner approval.

### PD-007: Repository name

- **Description:** `AgentForge`.
- **Status:** APPROVED · **Options considered:** Owner decision. · **Rationale:** Owner decision.
- **Consequences:** Matches the project name (PD-001).
- **Dependencies:** PD-001. · **Approval requirement:** Change needs owner approval.

### PD-008: Repository visibility

- **Description:** Public.
- **Status:** APPROVED · **Options considered:** Owner decision. · **Rationale:** Owner decision.
- **Consequences:** Everything committed is public. The no-secrets rule applies (AC-016).
- **Dependencies:** PD-006, PD-007. · **Approval requirement:** Change needs owner approval.

### PD-009: Development methodology

- **Description:** Milestone-driven development with explicit human acceptance.
- **Status:** APPROVED · **Options considered:** Owner decision. · **Rationale:** Owner decision.
- **Consequences:** No milestone is marked accepted without the owner's explicit statement. PROMPT-002 starts only after the owner authorizes it.
- **Dependencies:** None. · **Approval requirement:** Change needs owner approval.

---

## Later decisions (each entry states its own status)

### PD-010: Tagline

- **Description:** "Forge better software with AI agents."
- **Status:** PROPOSED. The brief calls it a "proposed tagline."
- **Options considered:** Use as given / revise.
- **Rationale:** Short, matches the name, and makes no unsupported claim.
- **Consequences:** Used in the README, marked as proposed.
- **Dependencies:** PD-001. · **Approval requirement:** Owner approval (Q-010).

### PD-011: Guiding priority order

- **Description:** Order of precedence for priorities when they conflict ([Product vision](PRODUCT_VISION.md#guiding-priorities)): correctness, security, ownership, simplicity, and so on.
- **Status:** PROPOSED · **Options considered:** Unordered list (as in the brief) / ordered list.
- **Rationale:** An ordering resolves trade-offs predictably, for example security over simplicity.
- **Consequences:** Feeds the Phase 3 constitution.
- **Dependencies:** PD-016. · **Approval requirement:** Owner approval during the Phase 3 review.

### PD-012: Initial target audience

- **Description:** Individual software developers using AI coding agents, open-source maintainers using AI coding agents, and developers working with existing Git repositories (U-01, U-02). The first release reaches Claude Code and Codex users (PD-004).
- **Status:** APPROVED (previously PROPOSED) · **Approval reference:** Checkpoint A, A3
- **Options considered:** All segments / beginners first / teams first / individuals and maintainers first ([Target users](TARGET_USERS.md)).
- **Rationale:** Matches the approved integrations, needs no excluded infrastructure, and the pain is most direct.
- **Consequences:** Small teams (U-03) and larger organizations (U-06) are secondary or future audiences. Team and enterprise features are deferred.
- **Dependencies:** PD-004. · **Approval requirement:** Change needs owner approval.

### PD-013: Skills-plus-verification MVP

- **Description:** The first usable release consists of original engineering principles, reusable skills, Claude Code and Codex integrations, shared task and workflow definitions, documentation and examples, basic compatibility validation, and deterministic, read-only scope verification.
- **Status:** APPROVED (previously PROPOSED as "Skills-first MVP") · **Approval reference:** Checkpoint A, A2
- **Options considered:** Options A, B, and C in [MVP definition](MVP_DEFINITION.md#option-evaluation). The owner approved the Option B direction.
- **Rationale:** Smallest release that tests AgentForge's own hypothesis rather than only adding more advisory content.
- **Consequences:** The MVP has two layers, one advisory and one deterministic. Automated build and test orchestration stays deferred.
- **Dependencies:** PD-004, PD-014, PD-030. · **Approval requirement:** Change needs owner approval.

### PD-014: Deterministic, read-only scope verification in MVP

- **Description:** The MVP compares actual repository changes with explicitly defined task boundaries, using a read-only, local check.
- **Status:** APPROVED as **P0** (previously OPEN) · **Approval reference:** Checkpoint A, A2
- **Options considered:** Exclude (Option A) / include minimal (Option B) / full verification engine (Option C).
- **Rationale:** It is the proposed main differentiator (A-003), it mitigates R-001 and R-017, and it is small and read-only.
- **Consequences:** PD-021 must be decided in Phase 2. A thin slice of Phases 6–7 is part of the MVP. The check detects violations after the fact; it does not prevent writes, and a pass doesn't prove correctness (R-002).
- **Not approved here:** detailed semantics (Q-013 to Q-028), language, runtime, and output formats.
- **Dependencies:** PD-021. · **Approval requirement:** Change needs owner approval.

### PD-015: Adopt AGENTS.md and Agent Skills formats

- **Description:** Shared instructions are delivered through AGENTS.md (with CLAUDE.md layering for Claude Code). Skills use the Agent Skills format.
- **Status:** PROPOSED · **Options considered:** Proprietary format / per-agent formats / open formats.
- **Rationale:** Both target agents support these formats (REF-001, REF-005, REF-006, REF-008, REF-009). It avoids ecosystem fragmentation.
- **Consequences:** Exposure to changes in those specs (R-009, A-005).
- **Dependencies:** PD-004. · **Approval requirement:** Owner approval in requirements or architecture.

### PD-016: Preliminary engineering philosophy

- **Description:** Principles EP-01 to EP-10 and the four control types ([Engineering philosophy](ENGINEERING_PHILOSOPHY.md)).
- **Status:** PROPOSED · **Options considered:** Adopt an existing framework's principles / write original ones.
- **Rationale:** Original wording, AgentForge's own identity, and no IP obligations.
- **Consequences:** Input to the Phase 3 constitution.
- **Dependencies:** None. · **Approval requirement:** Owner review now; binding approval in Phase 3.

### PD-017: Proportional process tiers

- **Description:** T0 Trivial, T1 Small, T2 Moderate, T3 High risk, with escalating requirements, verification, and approvals.
- **Status:** PROPOSED. The owner supplied these names and examples in PROMPT-001.1 as *preliminary* guidance; the final definitions are not approved. · **Options considered:** Single process / two levels / four tiers.
- **Rationale:** Mitigates R-003. Fits the brief's requirement for proportionality.
- **Consequences:** Tier criteria must be specified in PROMPT-002. They must be based on risk, not only on file count or lines of code.
- **Dependencies:** PD-016. · **Approval requirement:** Owner approval (Q-009).

### PD-018: Local-first, no telemetry, no required services

- **Description:** AgentForge runs locally, collects no telemetry, and needs no external services.
- **Status:** PROPOSED · **Options considered:** Optional opt-in telemetry / none.
- **Rationale:** Privacy, trust, and simplicity. Also required by the milestone rules.
- **Consequences:** Adoption is measured only through voluntary channels (SM-14, SM-15).
- **Dependencies:** None. · **Approval requirement:** Owner approval.

### PD-019: Complement, don't replace, existing frameworks

- **Description:** AgentForge interoperates with AGENTS.md, Agent Skills, and frameworks such as Spec Kit, OpenSpec, and Superpowers. It does not bundle or copy third-party content.
- **Status:** PROPOSED · **Rationale:** R-014, R-017, and the brief's interoperability priority. · **Consequences:** Possible co-existence testing later (P2). · **Approval requirement:** Owner approval.

### PD-020: Copyright holder in LICENSE

- **Description:** `Copyright (c) 2026 Limhai12-OB`.
- **Status:** APPROVED (previously PROPOSED) · **Approval reference:** Checkpoint A, A4
- **Options considered:** GitHub account name (approved) / owner's legal name / "AgentForge contributors."
- **Rationale:** The approved repository owner identity (PD-006) and the local Git user match. No legal identity was invented.
- **Consequences:** `LICENSE` needs no change; it already names this holder. No legal name or other holder is added.
- **Dependencies:** PD-005. · **Approval requirement:** Change needs owner approval.

### PD-021: Implementation runtime and language

- **Description:** The language and runtime for any AgentForge tooling, for example a shell script, Node.js, Python, or a compiled binary.
- **Status:** OPEN. Not decided in discovery, to avoid premature architecture.
- **Options considered:** Listed above. Trade-offs: install friction, cross-platform support, dependency surface, contributor familiarity.
- **Consequences:** Now that PD-014 is approved, this blocks implementation of the scope check. It does not block requirements engineering.
- **Dependencies:** PD-014, PD-025. · **Approval requirement:** Owner approval in Phase 2.

### PD-022: Vulnerability reporting channel

- **Description:** Use GitHub private vulnerability reporting for this repository. If the option is ever unavailable, reporters open a minimal public issue asking for a private channel and give no details ([SECURITY.md](../../SECURITY.md)).
- **Status:** APPROVED (previously PROPOSED) · **Approval reference:** Checkpoint A, A6
- **Rationale:** A private channel without inventing a contact address.
- **Implementation state:** **Enabled.** The owner enabled it, and GitHub's public API returned `"enabled": true` on 2026-12-23 (REF-070). It was disabled when checked on 2026-12-22 ([history](DISCOVERY_REMEDIATION.md#private-vulnerability-reporting-history)).
- **Consequences:** `SECURITY.md` names this as the preferred channel. The setting should be checked again before the first release (Phase 10).
- **Dependencies:** PD-006. · **Approval requirement:** Change needs owner approval.

### PD-023: Code of conduct approach

- **Description:** A short, original code of conduct with enforcement by the maintainer through the private reporting channel.
- **Status:** PROPOSED · **Options considered:** Adopt Contributor Covenant (requires its license attribution) / original short code.
- **Rationale:** Lightweight. No third-party text, so no attribution obligations.
- **Consequences:** The owner may prefer the widely recognized Contributor Covenant later.
- **Approval requirement:** Owner approval (Q-007).

### PD-024: Response to naming conflicts

- **Description:** Keep the name AgentForge for the project and the repository, and acknowledge the existing "AgentForge" projects and packages (R-013).
- **Status:** APPROVED (previously OPEN) · **Approval reference:** Checkpoint A, A1
- **Options considered:** Keep the name with distinct package identifiers / keep the name and get a trademark review / rename.
- **Rationale:** Owner decision.
- **Consequences:** No automatic rename and no claim of trademark clearance. Discoverability and legal questions stay open (RL-06). Final package naming is **not** decided; a distinct or scoped identifier should be evaluated with PD-025.
- **Dependencies:** PD-001, PD-025. · **Approval requirement:** Change needs owner approval.

### PD-025: Distribution channel

- **Description:** How users obtain AgentForge, for example git clone, agent plugin marketplaces, npm, PyPI, or Homebrew.
- **Status:** DEFERRED to Phase 2 or Phase 10. Note that the PyPI name `agentforge` is taken (REF-063).
- **Dependencies:** PD-021, PD-024. · **Approval requirement:** Owner approval.

### PD-026: Benchmark execution

- **Description:** Running model evaluations.
- **Status:** DEFERRED to Phase 9, because of cost and the need for a stable product. Design only for now ([Evaluation strategy](EVALUATION_STRATEGY.md)).
- **Approval requirement:** Owner approval, including budget.

### PD-027: Out-of-scope list

- **Description:** Exclusions in [Product scope](PRODUCT_SCOPE.md#out-of-scope).
- **Status:** PROPOSED · **Rationale:** Required by the brief. Mitigates R-016. · **Approval requirement:** Owner approval. Each exception needs separate approval.

### PD-028: Preliminary roadmap

- **Description:** Phases 0–10 in [Development roadmap](../planning/DEVELOPMENT_ROADMAP.md), with no dates.
- **Status:** PROPOSED · **Approval requirement:** Owner approval. It can be revised at each milestone.

### PD-029: Agent instruction files for this repository

- **Description:** Whether AgentForge's own repository should get AGENTS.md / CLAUDE.md, "dogfooding" AgentForge on itself.
- **Status:** DEFERRED until the Phase 3 constitution exists. None were created in this milestone, so that no unapproved rules are imposed.
- **Approval requirement:** Owner approval.

### PD-030: Initial skill portfolio

- **Description:** Six initial skills: Project Discovery, Task Planning, Controlled Implementation, Systematic Debugging, Verification, and Code Review ([Skill portfolio](SKILL_PORTFOLIO.md)).
- **Status:** APPROVED (new; previously open question Q-005) · **Approval reference:** Checkpoint A, A5
- **Options considered:** The discovery proposal (requirements/task definition as its own skill, no verification skill) / the approved six / a larger set.
- **Rationale:** Few, focused skills. Security, documentation, and maintainability concerns go into the relevant skills instead of adding more.
- **Consequences:** Requirements analysis is folded into Task Planning, and Verification becomes its own skill. Skill identifiers and trigger text are still proposals (Q-029).
- **Dependencies:** PD-013, PD-015. · **Approval requirement:** Adding or removing a skill needs owner approval.

### PD-031: Git metadata privacy

- **Description:** Commits use the owner's verified GitHub noreply address, set in repository-local Git configuration. The unpublished discovery commit was rewritten once to remove a personal address.
- **Status:** APPROVED (new) · **Approval reference:** Checkpoint A, A7
- **Options considered:** Publish as is / repository-local noreply identity / change the global configuration.
- **Rationale:** Commit metadata is public and hard to retract after publishing.
- **Consequences:** The original commit hash changed. Published history is never rewritten. A fresh clone needs the local setting again, because Git doesn't copy local configuration.
- **Dependencies:** PD-008. · **Approval requirement:** Any further history rewrite needs owner approval.

### PD-032: Publishing the discovery baseline

- **Description:** Push the validated, privacy-remediated baseline to `origin/main`.
- **Status:** APPROVED (new; previously open question Q-012) · **Approval reference:** Checkpoint A, A8
- **Options considered:** Hold / push after remediation and validation.
- **Rationale:** Owner decision, conditional on successful validation.
- **Consequences:** No force-push, release, or version tag. Publishing is not milestone acceptance (PD-009).
- **Implementation state:** Published on 2026-12-22 (commit `99306a2`). The owner separately authorized the closure commit in PROMPT-001.2.
- **Dependencies:** PD-031. · **Approval requirement:** Applies to this baseline only.
