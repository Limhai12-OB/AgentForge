# Target Users

No user research was performed in this milestone (RL-07). The owner approved the primary audience (PD-012, Checkpoint A3). The descriptions of what these users need remain **assumptions**.

## Candidate segments

| ID | Segment | Main need | Fit with AgentForge's direction | Priority |
|---|---|---|---|---|
| U-01 | Individual professional developers using Claude Code or Codex on real repositories | Fewer surprises in diffs; trustworthy "done" | High: owns the repo, chooses tooling, feels the supervision cost | **Primary** |
| U-02 | Open-source maintainers | Reviewable contributions; scope discipline; protected paths | High: AI-assisted changes arrive often and must be reviewed | **Primary** |
| U-03 | Small software engineering teams (2–10) | Consistent agent behavior across members and agents | Medium-high: shared configuration and verification matter | Secondary (after MVP) |
| U-04 | AI-assisted developers new to engineering discipline, including "vibe coders" | Guardrails and guidance | Medium: benefits a lot, but is less likely to tolerate process | Secondary |
| U-05 | Students and researchers | Learning engineering practice; reproducible experiments | Medium: the evaluation work may interest researchers | Secondary (Phase 9) |
| U-06 | Larger engineering organizations | Governance, audit, policy | Low for now: needs enterprise features that are out of scope | Future |

## Approved initial audience

**Primary: U-01 and U-02**, working in existing Git repositories:

- individual software developers using AI coding agents
- open-source maintainers using AI coding agents
- developers working with existing Git repositories

The first release supports Claude Code and Codex (PD-004), so in practice it reaches users of those two agents first.

Why:

- They match the approved initial integrations (PD-004).
- They can adopt AgentForge without organizational approval.
- Their pain is the most direct: they review every AI-generated diff themselves.
- They tolerate lightweight, file-based tooling, and they will report problems.
- Serving them needs none of the excluded infrastructure, such as authentication, hosting, or administration.

**Deliberately not optimized for in the first release:**

- Users who don't use Git. Scope verification depends on Git.
- Users of agents other than Claude Code and Codex. Formats are chosen to keep this possible later.
- Organizations that need central policy management or audit reporting.
- Non-technical users who expect a graphical interface.

## Primary user profile (assumption)

- Works in an existing repository with tests and/or a build.
- Uses at least one of Claude Code or Codex, and sometimes switches between them.
- Already has, or would accept, an AGENTS.md or CLAUDE.md file.
- Wants less babysitting, not more ceremony.
- Will reject a tool that adds noticeable friction to small tasks. This is the reason for the proportionality principle (EP-10).

## Open questions

Q-002 (audience) is resolved. Q-008 asks whether light user validation should happen before requirements are finalized.
