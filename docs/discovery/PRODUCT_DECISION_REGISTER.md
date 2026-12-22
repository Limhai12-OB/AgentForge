# Product Decision Register

**Statuses:** APPROVED · PROPOSED · OPEN · DEFERRED · SUPERSEDED.
Only decisions the project owner has explicitly approved are marked **APPROVED**. The approved entries come from the owner's PROMPT-001 brief (Section 2).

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
| PD-012 | Initial target audience | PROPOSED |
| PD-013 | Skills-first MVP | PROPOSED |
| PD-014 | Minimal deterministic scope check in MVP | OPEN |
| PD-015 | Adopt AGENTS.md and Agent Skills formats | PROPOSED |
| PD-016 | Preliminary engineering philosophy | PROPOSED |
| PD-017 | Proportional process tiers | PROPOSED |
| PD-018 | Local-first, no telemetry, no required services | PROPOSED |
| PD-019 | Complement, don't replace, existing frameworks | PROPOSED |
| PD-020 | Copyright holder in LICENSE | PROPOSED |
| PD-021 | Implementation runtime and language | OPEN |
| PD-022 | Vulnerability reporting channel | PROPOSED |
| PD-023 | Code of conduct approach | PROPOSED |
| PD-024 | Response to naming conflicts | OPEN |
| PD-025 | Distribution channel | DEFERRED |
| PD-026 | Benchmark execution | DEFERRED |
| PD-027 | Out-of-scope list | PROPOSED |
| PD-028 | Preliminary roadmap | PROPOSED |
| PD-029 | Agent instruction files for this repository | DEFERRED |

---

## Approved decisions

### PD-001: Project name
- **Description:** The project is named **AgentForge**.
- **Status:** APPROVED
- **Options considered:** Owner decision. Not re-evaluated.
- **Rationale:** Owner decision.
- **Consequences:** Naming conflicts exist (R-013). Handling them is PD-024. The name stays unchanged unless the owner approves otherwise.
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
- **Consequences:** `LICENSE` contains the standard MIT text. The copyright holder line is PD-020.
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

## Proposed, open, and deferred decisions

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
- **Description:** Individual developers and OSS maintainers using Claude Code or Codex on existing Git repositories (U-01, U-02).
- **Status:** PROPOSED
- **Options considered:** All segments / beginners first / teams first / individuals and maintainers first ([Target users](TARGET_USERS.md)).
- **Rationale:** Matches the approved integrations, needs no excluded infrastructure, and the pain is most direct.
- **Consequences:** Team and enterprise features are deferred.
- **Dependencies:** PD-004. · **Approval requirement:** Owner approval (Q-002).

### PD-013: Skills-first MVP
- **Description:** The first release consists of principles, a small skill set, both integrations, workflow formats, documentation, examples, and basic compatibility validation.
- **Status:** PROPOSED · **Options considered:** Options A, B, and C in [MVP definition](MVP_DEFINITION.md#option-evaluation).
- **Rationale:** Smallest useful release.
- **Consequences:** Most capabilities are P1 or later.
- **Dependencies:** PD-014. · **Approval requirement:** Owner approval (Q-001).

### PD-014: Minimal deterministic scope check in MVP
- **Description:** Whether the MVP includes a small, read-only, local check of the Git change against declared allowed and protected paths.
- **Status:** OPEN. **Recommendation: include it (Option B).**
- **Options considered:** Exclude (Option A) / include minimal (Option B) / full verification engine (Option C).
- **Rationale for recommendation:** It is the main differentiator (A-003), it mitigates R-001 and R-017, and it is small and read-only.
- **Consequences:** If included, PD-021 must be decided in Phase 2, and a thin slice of Phases 6–7 moves forward. If excluded, the MVP is advisory only.
- **Dependencies:** PD-021. · **Approval requirement:** Owner decision (Q-001).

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
- **Description:** T0 Trivial, T1 Standard, T2 Significant, T3 Critical, with escalating requirements, verification, and approvals.
- **Status:** PROPOSED · **Options considered:** Single process / two levels / four tiers.
- **Rationale:** Mitigates R-003. Fits the brief's requirement for proportionality.
- **Consequences:** Tier criteria must be specified in requirements.
- **Dependencies:** PD-016. · **Approval requirement:** Owner approval.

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
- **Status:** PROPOSED
- **Options considered:** GitHub account name (used) / owner's legal name / "AgentForge contributors."
- **Rationale:** The approved repository owner identity (PD-006) and the local Git user match. No legal identity was invented.
- **Consequences:** The owner may substitute a legal name. The rest of the MIT text doesn't change.
- **Dependencies:** PD-005. · **Approval requirement:** Owner confirmation (Q-004).

### PD-021: Implementation runtime and language
- **Description:** The language and runtime for any AgentForge tooling, for example a shell script, Node.js, Python, or a compiled binary.
- **Status:** OPEN. Not decided in discovery, to avoid premature architecture.
- **Options considered:** Listed above. Trade-offs: install friction, cross-platform support, dependency surface, contributor familiarity.
- **Consequences:** Blocks implementation if PD-014 is approved.
- **Dependencies:** PD-014, PD-025. · **Approval requirement:** Owner approval in Phase 2.

### PD-022: Vulnerability reporting channel
- **Description:** Use GitHub private vulnerability reporting for this repository. Until the owner confirms it is enabled, reporters open a minimal public issue asking for a private channel and give no details ([SECURITY.md](../../SECURITY.md)).
- **Status:** PROPOSED · **Rationale:** No email address was invented. Whether the feature is enabled couldn't be verified locally.
- **Consequences:** The owner should enable the feature in repository settings.
- **Approval requirement:** Owner action and confirmation (Q-006).

### PD-023: Code of conduct approach
- **Description:** A short, original code of conduct with enforcement by the maintainer through the private reporting channel.
- **Status:** PROPOSED · **Options considered:** Adopt Contributor Covenant (requires its license attribution) / original short code.
- **Rationale:** Lightweight. No third-party text, so no attribution obligations.
- **Consequences:** The owner may prefer the widely recognized Contributor Covenant later.
- **Approval requirement:** Owner approval (Q-007).

### PD-024: Response to naming conflicts
- **Description:** How to respond to existing "AgentForge" projects and packages (R-013).
- **Status:** OPEN
- **Options considered:** Keep the name with distinct package identifiers / keep the name and get a trademark review / rename (requires superseding PD-001).
- **Consequences:** Affects package names, discoverability, and legal exposure.
- **Dependencies:** PD-001, PD-025. · **Approval requirement:** Owner decision (Q-003).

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
