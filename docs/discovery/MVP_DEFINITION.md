# MVP Definition

**Status: direction APPROVED** (PD-013, PD-014, PD-030; Checkpoint A). Detailed requirements are not written yet, and **nothing is implemented**.

## Priority definitions

| Priority | Meaning |
|---|---|
| **P0** | Essential for the first usable release. Without it, the release doesn't deliver its core value. |
| **P1** | Important right after the first release. Planned next. |
| **P2** | Long-term enhancement. Kept in view but not planned. |
| **Out of scope** | Excluded unless the owner approves an exception ([Product scope](PRODUCT_SCOPE.md#out-of-scope)). |

## MVP goal

A developer using Claude Code or Codex on an existing Git repository can:

1. Install AgentForge's principles and six skills with documented manual steps.
2. Give the agent a task with an explicit scope and acceptance criteria, sized to the task.
3. Get a completion report that ties each criterion to evidence or marks it unverified.
4. Run a deterministic, read-only check that flags changes outside the declared scope or touching protected paths.

The same content works in both agents. The primary audience is in [Target users](TARGET_USERS.md#approved-initial-audience).

## The two MVP layers

The layers complement each other and must never be presented as the same thing.

### Layer 1: Behavioral guidance (advisory)

Engineering principles, reusable skills, task workflows, project-specific context, agent-compatible instruction formats, and completion reporting conventions.

- It is **not a security boundary**.
- Agent compliance **cannot be guaranteed** (R-001).

### Layer 2: Deterministic verification

A read-only check that compares actual repository changes with explicitly defined task boundaries. Intended capabilities, at product level:

- inspect the relevant Git changes
- validate changed paths against allowed paths
- detect changes to protected paths
- identify out-of-scope changes
- return a clear **pass**, **fail**, or **indeterminate** result
- give reproducible findings: the same input gives the same result
- provide a machine-consumable status and human-readable evidence

Its limits:

- It **does not prevent** unauthorized writes. It reports them after they happen.
- A pass **does not prove** functional correctness, security, or that all requirements are met (R-002).
- It doesn't run builds or tests. That orchestration is deferred.

These are not technical specifications. The detailed semantics are open requirements questions ([Q-013 to Q-028](OPEN_QUESTIONS.md#scope-verification-questions-for-prompt-002)).

The [Skill portfolio](SKILL_PORTFOLIO.md#verification-skill-and-verification-engine) compares the Verification skill with this engine.

## Option evaluation

This is the analysis the owner's decision was based on. **Outcome: the Option B direction was approved** (Checkpoint A, A2).

### Option A: Skills-only MVP

Principles, skills, integrations, workflow definitions, documentation, examples, and basic compatibility validation. No executable tooling.

| Pros | Cons |
|---|---|
| Fastest to deliver; no runtime or dependency decisions | **Entirely advisory**: no guarantee anything is followed |
| No install toolchain; nothing executes | Overlaps heavily with Superpowers, Spec Kit, OpenSpec, and Karpathy Skills ([Competitive landscape](COMPETITIVE_LANDSCAPE.md)) |
| Low security surface | Doesn't show the proposed differentiator (S-06) |
| Easy to evaluate early | Weak evidence for the research question |

### Option B: Skills plus a minimal deterministic scope check (**approved direction**)

Everything in Option A, plus one small, read-only, local check. It compares the Git working-tree or branch change against the task's declared allowed and protected paths, then reports violations and a change summary.

| Pros | Cons |
|---|---|
| Delivers the differentiator from the first release | Requires an early runtime and packaging decision (PD-021), part of Phase 2 |
| Agent-independent: the same result whichever agent made the change | Moves a thin slice of Phases 6–7 into the MVP |
| Small and read-only: no network, no writes, no command execution beyond `git` | Path rules only catch *where* something changed, not *whether it is correct* (R-002) |
| Gives the first deterministic metric for evaluation (out-of-scope changes) | More to maintain and test |

### Option C: Skills plus a full CLI and verification engine

Adds test and build execution, evidence collection, and quality gate reports.

| Pros | Cons |
|---|---|
| Most complete experience | Runs project commands, which is a larger security surface (R-005) |
| | Much larger scope; delays the first release; premature architecture risk |

**Why Option B:** it is the smallest release that tests AgentForge's actual hypothesis. Test and build execution (Option C) is deferred and needs separate approval.

## MVP capability classification

References use [Capability map](PRODUCT_CAPABILITY_MAP.md) IDs.

### P0: first usable release

- Original engineering principles, a compact core (CAP-BG-01, CAP-BG-04, CAP-BG-05).
- Instruction delivery and project-rule layering (CAP-BG-02, CAP-BG-03, CAP-GV-03).
- Six skills: Project Discovery, Task Planning, Controlled Implementation, Systematic Debugging, Verification, and Code Review ([Skill portfolio](SKILL_PORTFOLIO.md); PD-030).
- Claude Code and Codex integrations from one shared source (CAP-AI-01 to CAP-AI-04).
- Basic compatibility validation: skill frontmatter conforms to the Agent Skills spec, and instruction size fits agent limits (CAP-AI-05 basic).
- Task definition, scope, acceptance criteria, and completion report formats (CAP-WF-01 to CAP-WF-03, CAP-WF-05, CAP-WF-06).
- Declared project constraints and protected paths (CAP-PC-05).
- Documented approval boundaries and sensitive operation policy (CAP-GV-01, CAP-GV-02 advisory).
- Installation and usage documentation, and two or three worked example scenarios drawn from [User scenarios](USER_SCENARIOS.md).
- Deterministic, read-only scope verification (CAP-VF-01 to CAP-VF-03, CAP-VF-09; PD-014).

### P1: after first release

Test and build execution and evidence collection (CAP-VF-04 to CAP-VF-07), only with separate owner approval. Agent-native enforcement such as hooks (CAP-AI-06, CAP-GV-02 deterministic). Automated install. Possible separate security review and documentation skills. Technology detection. Checkpoints. Exception handling. Evaluation task design.

### P2: long-term

Additional agents. Architecture documentation support. Auditability records. Dependency-change detection. Full benchmark suite and baseline comparisons.

### Out of scope

Everything listed in [Product scope: out of scope](PRODUCT_SCOPE.md#out-of-scope).

## MVP exit signals (proposed)

These are inputs to requirements engineering, not final acceptance criteria:

- A first-time user can install and complete scenarios S-03 and S-04 in both agents by following the documentation alone.
- All shipped skills pass the Agent Skills reference validation (`skills-ref validate`; REF-003), or an equivalent documented check.
- The always-loaded instruction footprint fits Codex's default 32 KiB cap together with a typical project AGENTS.md (headroom to be set in requirements).
- The scope check gives correct results on a documented set of fixture cases, including indeterminate ones.
- No telemetry, no network calls, no secrets in the repository.
