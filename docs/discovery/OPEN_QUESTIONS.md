# Open Questions for the Project Owner

Ordered by how much each answer affects the MVP and PROMPT-002 (Product Requirements Engineering). Each question links to its decision entry in the [Decision register](PRODUCT_DECISION_REGISTER.md).

## Needed before requirements engineering

| ID | Question | Recommendation | Decision | Blocks |
|---|---|---|---|---|
| Q-001 | Should the first release include a minimal, read-only deterministic scope check (Option B), or be skills-only (Option A)? | **Option B** | PD-013, PD-014 | MVP requirements; Phase 2 |
| Q-002 | Do you confirm the initial target audience: individual developers and OSS maintainers using Claude Code or Codex on existing Git repositories? | Confirm | PD-012 | User requirements |
| Q-003 | How should we respond to the "AgentForge" naming conflicts (same-category GitHub project, PyPI name taken, similar "Agentforce" brand)? Keep with distinct package names, get a trademark review, or consider renaming? | Keep the name for now; choose distinct package identifiers; get a trademark check before public promotion | PD-024 | Distribution; public launch |
| Q-004 | Should the LICENSE copyright holder stay as `Limhai12-OB`, or use a legal name or "AgentForge contributors"? | Your choice; the current text uses the GitHub account name of the approved repository owner | PD-020 | Nothing technical; legal clarity |
| Q-005 | Which skills are in the P0 set? Proposed: project discovery, requirements/task definition, planning, scoped implementation, debugging, code review (about 6). | Keep it at 7 or fewer | CAP-SK-* | Skill requirements |
| Q-006 | Will you enable GitHub private vulnerability reporting for the repository (or give a preferred security contact)? | Enable it | PD-022 | SECURITY.md accuracy |

## Can be answered during requirements

| ID | Question | Recommendation | Decision |
|---|---|---|---|
| Q-007 | Short original code of conduct (current) or the Contributor Covenant (with its attribution)? | Keep the original for now | PD-023 |
| Q-008 | Should light user validation (a few conversations with target users) happen before requirements are finalized? | Yes, if feasible; it lowers the risk in A-001 to A-003 | RL-07 |
| Q-009 | Do you approve the proportional tiers (T0–T3) as the basis for workflow requirements? | Approve | PD-017 |
| Q-010 | Do you approve the tagline "Forge better software with AI agents."? | Approve | PD-010 |
| Q-011 | Do you approve local-first operation with no telemetry and no required external services? | Approve | PD-018 |
| Q-012 | Do you want to push this milestone's commit to `origin/main` now? (The commit was created locally; push was not performed without explicit authorization.) | Push after review | — |

## Deferred (no answer needed now)

- Implementation runtime (PD-021): Phase 2.
- Distribution channel (PD-025): Phase 2 or 10.
- Benchmark budget and execution (PD-026): Phase 9.
- Agent instruction files for this repository (PD-029): after Phase 3.
