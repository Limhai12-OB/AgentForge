# Assumptions and Constraints

## Assumptions

Assumptions are believed true but not verified. Each one names how it could be checked.

| ID | Assumption | Basis | How to validate | If false |
|---|---|---|---|---|
| A-001 | Primary users already use Claude Code or Codex in Git repositories | Approved integrations (PD-004) | User conversations (Q-008); issue feedback | Revisit audience (PD-012) |
| A-002 | Users value verifiable completion enough to accept small process overhead | Problem hypotheses P-06, P-07, P-11 | Usability sessions; SM-14, SM-15 | Shrink process further; emphasize optional checks |
| A-003 | Deterministic, agent-independent scope verification is a meaningful differentiator | Not described in reviewed sources ([Competitive landscape §4](COMPETITIVE_LANDSCAPE.md#4-differentiation-hypothesis)) | Broader survey (RL-01, RL-02) | Reposition toward integration with existing frameworks |
| A-004 | One Agent Skills source can serve both Claude Code and Codex with thin adaptation | REF-003, REF-006, REF-009; Spec Kit and OpenSpec do this (REF-021 to REF-023) | Compatibility tests in Phase 5 | Maintain per-agent variants |
| A-005 | AGENTS.md and Agent Skills remain stable, widely supported formats | Stewardship and adoption claims (REF-001); vendor docs | Monitor specs at each milestone | Adapter changes |
| A-006 | Path-based scope declarations are expressive enough for most T1/T2 tasks | Common practice of file-level review | Fixture cases; pilot tasks | Add finer-grained rules later (P2) |
| A-007 | Users accept a small local tool (if PD-014) without significant friction | Spec Kit and OpenSpec ship CLIs (REF-020, REF-023) | Usability sessions | Fall back to Option A |
| A-008 | The project owner has capacity to review each milestone | Approved methodology (PD-009) | — | Slower milestones, not lower quality |

## Constraints

Constraints are fixed conditions the project must work within.

| ID | Constraint | Source |
|---|---|---|
| C-001 | Name, category, direction, initial integrations, license, repository, visibility, and methodology are approved and fixed | PD-001 to PD-009 |
| C-002 | MIT license for AgentForge's own code and documentation | PD-005 |
| C-003 | Milestones advance only after explicit human acceptance | PD-009 |
| C-004 | Agent instructions are advisory; enforcement needs deterministic tooling or agent-native mechanisms | REF-005 |
| C-005 | Codex project instructions stop being added past `project_doc_max_bytes` (32 KiB default) | REF-008 |
| C-006 | Claude Code recommends CLAUDE.md files under 200 lines; it reads AGENTS.md only when no CLAUDE.md is present, unless CLAUDE.md imports it | REF-005 |
| C-007 | Skills must follow Agent Skills constraints (name ≤ 64 chars, matches directory; description ≤ 1,024 chars) | REF-003 |
| C-008 | No telemetry and no required external services (proposed; becomes a constraint if PD-018 is approved) | PD-018 |
| C-009 | No third-party content reused without a license review and attribution | Milestone rules; [References: IP notes](../references/RESEARCH_REFERENCES.md#intellectual-property-notes) |
| C-010 | Maintainer capacity is limited; a single maintainer is assumed at this stage | Repository state (one owner account; no commit history yet) |
