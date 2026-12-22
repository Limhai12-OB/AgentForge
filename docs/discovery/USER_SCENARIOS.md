# User Scenarios and Jobs to Be Done

These scenarios describe what the primary users ([U-01, U-02](TARGET_USERS.md)) are trying to get done. Each one names the capabilities involved ([Capability map](PRODUCT_CAPABILITY_MAP.md)) and whether the approved MVP direction covers it ([MVP definition](MVP_DEFINITION.md)). [Skill portfolio](SKILL_PORTFOLIO.md) maps each skill to these scenarios.

They describe intended future behavior. **None of this is implemented.**

Job format: *When [situation], I want to [motivation], so I can [outcome].*

## Scenarios

### S-01: Integrate AgentForge into an existing repository

- **Job:** When I adopt AgentForge in an established repository, I want it to fit my existing conventions and instruction files, so I can get structure without rewriting my setup.
- **Flow:** The developer adds AgentForge content. Existing AGENTS.md and CLAUDE.md content is kept, and AgentForge content is added alongside it or imported. The agent runs a project-discovery skill to record the stack, test and build commands, and protected paths.
- **Success looks like:** No existing instruction is overwritten. The resulting instruction size stays within agent limits (Codex `project_doc_max_bytes`; REF-008). Everything added can be removed cleanly.
- **Capabilities:** Agent integrations, Project context.
- **MVP:** Yes (manual installation documented).

### S-02: Start a new software project

- **Job:** When I start a new project with an agent, I want the agent to settle requirements and constraints before generating code, so I can avoid an over-engineered first version.
- **Flow:** The Task Planning skill clarifies goals, constraints, and acceptance criteria, then proposes the smallest viable structure.
- **Capabilities:** Skills (task planning), Behavioral guidance.
- **MVP:** Partly. Skills are included; no project scaffolding is.

### S-03: Ask an agent to implement a feature

- **Job:** When I ask for a feature, I want the agent to restate scope and acceptance criteria, implement only that, and report evidence, so I can review quickly and trust the result.
- **Flow:**
  1. Task definition with goal, allowed paths, and acceptance criteria. Its size depends on risk (EP-10).
  2. Implementation within those boundaries.
  3. Verification: the agent runs the project's tests and build; the scope check runs independently.
  4. Completion report linking each criterion to evidence.
- **Capabilities:** Workflow management, Skills, Verification.
- **MVP:** Yes, including the scope check (PD-014).

### S-04: Fix a software defect

- **Job:** When there's a bug, I want the agent to reproduce it, find the root cause, fix it minimally, and prove the fix, so I can merge without fear of regressions.
- **Flow:** Reproduce, ideally with a failing test → diagnose → minimal fix → test passes → no unrelated changes.
- **Proportionality:** A simple bug uses a lightweight task definition, not a full specification.
- **MVP:** Yes (Systematic Debugging skill).

### S-05: Review AI-generated changes

- **Job:** When I review an agent's change, I want a structured summary of what changed, why, and what evidence exists, so I can spend my attention on judgment instead of reconstruction.
- **Capabilities:** Skills (code review), Verification (evidence collection), Completion reporting.
- **MVP:** Yes (review skill and completion report format).

### S-06: Detect changes outside approved scope

- **Job:** When the agent changes files I didn't expect, I want this flagged automatically, so I can catch scope creep and unrelated edits.
- **Flow:** The task declares allowed and protected paths. A deterministic check compares the Git change against them and reports violations. It runs whether or not the agent "remembered."
- **Note:** This is the main differentiating scenario ([Competitive landscape §4](COMPETITIVE_LANDSCAPE.md#4-differentiation-hypothesis)).
- **Limits:** The check runs after changes are made. It reports violations but does not prevent them, and a pass says nothing about correctness.
- **MVP:** Yes, P0 (PD-014).

### S-07: Verify task completion

- **Job:** When the agent says it's finished, I want completion to require evidence, so I'm not misled by unsupported claims.
- **Flow:** The completion report lists each acceptance criterion with its evidence (command, result, or file reference) or marks it explicitly as unverified.
- **MVP:** Yes (Verification skill and completion report format, both advisory). Deterministic validation of the report is P1.

### S-08: Switch between Claude Code and Codex

- **Job:** When I move between Claude Code and Codex, I want the same engineering rules and skills to apply, so my process doesn't depend on which agent I'm using.
- **Flow:** One shared source of instructions and skills, with thin agent-specific placement: `.claude/skills/` for Claude Code and `.agents/skills/` for Codex (REF-006, REF-009), and CLAUDE.md importing or deferring to AGENTS.md (REF-005).
- **MVP:** Yes. Compatibility validation is included.

### S-09: Preserve project-specific engineering instructions

- **Job:** When my project has its own rules, I want AgentForge to keep them and give them precedence, so AgentForge's defaults never override local decisions.
- **Flow:** Project rules are kept in separate, owner-controlled locations. AgentForge content is clearly delimited and can be upgraded without touching project content.
- **MVP:** Yes (documented layering convention).

---

## Scenario-to-priority summary

| Scenario | MVP (P0) | Later |
|---|---|---|
| S-01 Integrate existing repo | Manual install | Automated install (P1) |
| S-02 New project | Skills | Scaffolding (out of scope for now) |
| S-03 Implement feature | Yes | Deterministic report validation (P1) |
| S-04 Fix defect | Yes | — |
| S-05 Review changes | Yes | — |
| S-06 Out-of-scope detection | Yes (deterministic, read-only) | — |
| S-07 Verify completion | Advisory format | Deterministic evidence checks (P1) |
| S-08 Switch agents | Yes | Additional agents (P2) |
| S-09 Preserve project rules | Yes | — |
