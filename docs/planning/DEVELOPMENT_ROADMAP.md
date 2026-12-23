# Development Roadmap (Preliminary)

**Status: PROPOSED (PD-028)**, updated for the approved MVP direction (PD-013, PD-014, PD-030). No dates are assigned and no delivery is guaranteed. Every phase ends with explicit owner acceptance (PD-009). The roadmap is revised at each milestone.

## Overview

| Phase | Name | Main output | Relation to MVP |
|---|---|---|---|
| 0 | Product discovery | This documentation baseline | Prerequisite |
| 1 | Requirements engineering | Product requirements, MVP acceptance criteria | Prerequisite |
| 2 | System architecture | Architecture, runtime decision (PD-021) | Prerequisite |
| 3 | Engineering constitution | Binding principles, control labels, tiers | **MVP** |
| 4 | Skills framework | P0 skills in Agent Skills format | **MVP** |
| 5 | Claude Code and Codex integrations | Shared source plus thin adapters; compatibility validation | **MVP** |
| 6 | CLI foundation | Minimal tool entry point | **MVP slice**: only what the scope check needs; rest P1 |
| 7 | Verification engine | Scope check (slice) → tests, build, evidence | **MVP slice**: read-only scope verification (P0); rest deferred |
| 8 | Project context engine | Deterministic discovery and conventions | P1 |
| 9 | Research and benchmarking | Evaluation per [strategy](../discovery/EVALUATION_STRATEGY.md) | P1/P2 |
| 10 | Open-source release readiness | First public release | Release gate |

**Ordering note.** Because PD-014 is approved, a thin, read-only slice of Phases 6–7 is delivered with Phases 3–5 as the first usable release, and the rest of Phases 6–7 follows. Phase 10 readiness work may run alongside other phases, but the release itself waits for owner approval.

---

## Phase 0: Product discovery

- **Objective:** A consistent discovery baseline: why, for whom, what, and what not.
- **Dependencies:** Approved decisions PD-001 to PD-009.
- **Deliverables:** `docs/discovery/*`, references, roadmap, status, and open-source foundation files.
- **Entry criteria:** Repository exists and owner decisions are recorded.
- **Exit criteria:** AC-001 to AC-018 assessed ([Discovery validation](../discovery/DISCOVERY_VALIDATION.md)) and RAC-001 to RAC-018 assessed ([Discovery remediation](../discovery/DISCOVERY_REMEDIATION.md)); owner accepts.
- **Major risks:** Unverified hypotheses (RL-07); naming (R-013).
- **Required owner approvals:** Milestone acceptance. Q-001 to Q-006 were answered at Checkpoint A.

## Phase 1: Requirements engineering

- **Objective:** Turn discovery into testable product requirements and MVP acceptance criteria.
- **Dependencies:** Phase 0 accepted.
- **Deliverables:** Functional and non-functional requirements with IDs; requirement traceability to problems (P-xx) and scenarios (S-xx); tier criteria (Q-009); requirements for the six approved skills; scope verification semantics (Q-013 to Q-028); instruction footprint budget.
- **Entry criteria:** Phase 0 accepted.
- **Exit criteria:** Every P0 capability has testable requirements; no unresolved conflicts with approved decisions.
- **Major risks:** Over-specification (R-003); scope expansion (R-016).
- **Required owner approvals:** Requirements baseline.

## Phase 2: System architecture

- **Objective:** Decide structure, runtime, packaging, and the boundaries between shared content and agent adapters.
- **Dependencies:** Phase 1.
- **Deliverables:** Architecture document; decision records for PD-021 and possibly PD-025; security model for any executable tooling.
- **Entry criteria:** Requirements baseline approved.
- **Exit criteria:** Architecture traces to requirements; security considerations for R-004 to R-008 addressed.
- **Major risks:** Premature complexity; dependency surface (R-008).
- **Required owner approvals:** Architecture and runtime choice.

## Phase 3: Engineering constitution

- **Objective:** A compact, binding, original constitution derived from the [preliminary philosophy](../discovery/ENGINEERING_PHILOSOPHY.md).
- **Dependencies:** Phases 1–2.
- **Deliverables:** Constitution core (always loaded, within footprint budget) and supporting reference material; control-type labels for every rule.
- **Entry criteria:** Footprint budget and tier criteria defined.
- **Exit criteria:** Fits Claude Code and Codex size constraints (C-005, C-006); reviewed for originality (R-014).
- **Major risks:** Instruction bloat (R-011); non-compliance (R-001).
- **Required owner approvals:** Constitution text.

## Phase 4: Skills framework

- **Objective:** The six approved skills ([Skill portfolio](../discovery/SKILL_PORTFOLIO.md), PD-030) in Agent Skills format.
- **Dependencies:** Phase 3.
- **Deliverables:** Skill directories; validation against the spec; usage examples.
- **Entry criteria:** Constitution approved; skill requirements and identifiers approved (Q-029).
- **Exit criteria:** All skills pass format validation; each maps to scenarios S-xx.
- **Major risks:** Overlap with existing frameworks (R-017); IP (R-014); name collisions (R-018).
- **Required owner approvals:** Skill content; any change to the approved set.

## Phase 5: Claude Code and Codex integrations

- **Objective:** One shared source of instructions and skills that works in both agents.
- **Dependencies:** Phases 3–4.
- **Deliverables:** Placement and layering conventions; installation documentation; compatibility validation; recorded tested agent versions.
- **Entry criteria:** Skills complete; vendor docs re-verified, including behavior tests for skill discovery (C-011).
- **Exit criteria:** Scenarios S-01, S-03, S-04, S-08, and S-09 work in both agents by following the docs.
- **Major risks:** Vendor changes (R-009, R-010).
- **Required owner approvals:** Integration approach.

## Phase 6: CLI foundation

- **Objective:** A minimal local tool entry point, only as large as the verification work needs.
- **Dependencies:** Phase 2 (runtime, PD-021). The scope is set by PD-014.
- **Deliverables:** Installable tool; configuration format for task scope; tests.
- **Entry criteria:** Runtime approved.
- **Exit criteria:** Installs cleanly on supported platforms; no network access; no telemetry.
- **Major risks:** Supply chain (R-008); untrusted configuration (R-006).
- **Required owner approvals:** Runtime, dependencies, configuration format.

## Phase 7: Verification engine

- **Objective:** Deterministic checks: read-only scope verification first (MVP). Tests, build, evidence, and quality-gate reporting come later and need separate approval.
- **Dependencies:** Phase 6.
- **Deliverables:** Scope check (allowed and protected paths); later, command execution under a safety model; evidence report.
- **Entry criteria:** Task definition format approved.
- **Exit criteria:** Fixture test suite passes; reports state their coverage limits (R-002).
- **Major risks:** False confidence (R-002); unsafe execution (R-005).
- **Required owner approvals:** Command-execution safety model.

## Phase 8: Project context engine

- **Objective:** Deterministic repository discovery: stack, commands, conventions.
- **Dependencies:** Phases 6–7.
- **Deliverables:** Detection for common ecosystems; generated context that respects the footprint budget.
- **Entry criteria:** Verification engine stable.
- **Exit criteria:** Correct detection on a documented set of sample repositories.
- **Major risks:** Context overhead (R-011); untrusted content (R-006).
- **Required owner approvals:** Supported ecosystems.

## Phase 9: Research and benchmarking

- **Objective:** Answer RQ-1 with a controlled evaluation.
- **Dependencies:** A stable AgentForge version (at least the MVP).
- **Deliverables:** Pre-registration; task set; harness; results report including negative results.
- **Entry criteria:** Budget approved (PD-026).
- **Exit criteria:** Reproducible results published with variance and limitations.
- **Major risks:** Benchmark bias (R-012); cost.
- **Required owner approvals:** Budget; pre-registration; publication.

## Phase 10: Open-source release readiness

- **Objective:** First public release.
- **Dependencies:** MVP phases complete, including the Phase 6–7 slice; trademark check (RL-06); distribution and package naming (PD-025).
- **Deliverables:** Release notes; versioning policy; installation verified from scratch; security policy confirmed.
- **Entry criteria:** MVP acceptance criteria met; private vulnerability reporting still enabled (PD-022; verified 2026-12-23).
- **Exit criteria:** Owner approves the release.
- **Major risks:** Naming conflicts (R-013); maintenance burden (R-015).
- **Required owner approvals:** Release, version, and announcement.
