# Open Questions

Questions keep their IDs after they are resolved, so every answer stays traceable. Decisions are in the [Decision register](PRODUCT_DECISION_REGISTER.md).

**No open question blocks the start of PROMPT-002** (Product Requirements Engineering). It still needs the owner's acceptance of Phase 0 and explicit authorization.

## Resolved at Checkpoint A (2026-12-22)

| ID | Question | Answer | Decision |
|---|---|---|---|
| Q-001 | Should the first release include a read-only deterministic scope check, or be skills-only? | Include it, as P0 | PD-013, PD-014 (A2) |
| Q-002 | Who is the initial target audience? | Individual developers and open-source maintainers using AI coding agents, and developers working with existing Git repositories | PD-012 (A3) |
| Q-003 | How should the project respond to the "AgentForge" naming conflicts? | Keep the name and acknowledge the conflicts. Package naming is still open (PD-025), and so is the trademark question (RL-06) | PD-024 (A1) |
| Q-004 | Who is the LICENSE copyright holder? | `Limhai12-OB` | PD-020 (A4) |
| Q-005 | Which skills are in the P0 set? | Project Discovery, Task Planning, Controlled Implementation, Systematic Debugging, Verification, Code Review | PD-030 (A5) |
| Q-006 | Will GitHub private vulnerability reporting be enabled? | Yes, authorized. **Action still pending:** it is not enabled yet ([manual step](DISCOVERY_REMEDIATION.md#manual-step-private-vulnerability-reporting)) | PD-022 (A6) |
| Q-012 | Push the discovery baseline to `origin/main`? | Yes, after remediation and validation | PD-032 (A8) |

## To answer during requirements (PROMPT-002)

### Product questions

| ID | Question | Recommendation | Decision |
|---|---|---|---|
| Q-007 | Short original code of conduct (current) or the Contributor Covenant (with its attribution)? | Keep the original for now | PD-023 |
| Q-008 | Should light user validation (a few conversations with target users) happen before requirements are finalized? | Yes, if feasible; it lowers the risk in A-001 to A-003 | RL-07 |
| Q-009 | What are the final T0–T3 definitions, classification rules, and mandatory requirements? | Start from the [preliminary tiers](ENGINEERING_PHILOSOPHY.md#2-proportionality); classify by risk, not size | PD-017 |
| Q-010 | Do you approve the tagline "Forge better software with AI agents."? | Approve | PD-010 |
| Q-011 | Do you approve local-first operation with no telemetry and no required external services? | Approve | PD-018 |
| Q-029 | What are the final skill identifiers, and should they share a prefix? | Decide with C-011 and R-018 in mind; names must describe the task | PD-030 |

### Scope verification questions for PROMPT-002

These define how the P0 scope check (PD-014) behaves. None has been answered.

| ID | Topic | Question |
|---|---|---|
| Q-013 | Baseline commit | Which commit is the change compared with, and who chooses it? |
| Q-014 | Staged and unstaged changes | Are both checked, and are they reported separately? |
| Q-015 | Untracked files | Do new untracked files count as changes? What about ignored files? |
| Q-016 | Renamed and deleted files | Must both the old and the new path be in scope? How are deletions judged? |
| Q-017 | Dirty working trees | How are changes that existed before the task told apart from task changes? |
| Q-018 | Path normalization | How are case, separators, Unicode, and relative paths handled across platforms? |
| Q-019 | Symbolic links | Is the link or its target checked? What if the target is outside the repository? |
| Q-020 | Submodules | Is a submodule one path, are its contents inspected, or is it unsupported? |
| Q-021 | Glob semantics | Which pattern syntax and matching rules apply? |
| Q-022 | Protected-path precedence | Does a protected path always win over an allowed path? |
| Q-023 | Changes to the task scope | What happens if the scope definition changes during the task? |
| Q-024 | Missing or invalid configuration | Is the result a failure or indeterminate? |
| Q-025 | Unsupported repository states | How are merges, rebases, shallow clones, and similar states reported? |
| Q-026 | Exit codes | How do exit codes map to pass, fail, indeterminate, and tool error? |
| Q-027 | Output formats | Which human-readable and machine-consumable formats are needed? |
| Q-028 | Trust and ownership of configuration | Who may define or change the boundaries, and how is a change by the agent itself detected? (R-006) |

## Deferred (no answer needed now)

- Programming language and runtime, including CLI framework and package manager (PD-021): Phase 2.
- Distribution channel and package namespace (PD-025): Phase 2 or 10.
- Benchmark budget and execution (PD-026): Phase 9.
- Agent instruction files for this repository (PD-029): after Phase 3.
