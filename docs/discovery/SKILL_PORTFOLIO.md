# Skill Portfolio (MVP)

**Status:** the six skills are **approved** (PD-030). Their descriptions here are **preliminary** product-level input to PROMPT-002. No skill has been written yet, and there are no `SKILL.md` files in this repository.

Security, documentation, and maintainability concerns are handled inside these skills rather than as extra skills.

## Overview

| # | Skill | Proposed identifier | Capability | Main scenarios |
|---|---|---|---|---|
| 1 | Project Discovery | `project-discovery` | CAP-SK-01 | S-01, S-08, S-09 |
| 2 | Task Planning | `task-planning` | CAP-SK-03 (includes CAP-SK-02) | S-02, S-03 |
| 3 | Controlled Implementation | `controlled-implementation` | CAP-SK-04 | S-02, S-03, S-04 |
| 4 | Systematic Debugging | `systematic-debugging` | CAP-SK-05 | S-04 |
| 5 | Verification | `verification` | CAP-SK-10 | S-03, S-04, S-07 |
| 6 | Code Review | `code-review` | CAP-SK-07 | S-05, S-06 |

Identifiers are **proposals** (Q-029). Two facts affect the final choice:

- By default, recent Codex CLI versions pick skills by name alone (C-011), so a name has to describe its task.
- Other frameworks may use the same names (R-018). A prefix is one option.

Typical order for a T2 task: Discovery → Planning → Implementation → Verification → Review. Debugging replaces or feeds Implementation when the task is a defect. Smaller tasks skip steps ([Proportionality](ENGINEERING_PHILOSOPHY.md#2-proportionality)).

## 1. Project Discovery

- **Purpose:** Understand the existing repository before changing it: conventions, architecture, technology stack, constraints, and relevant documentation.
- **Intended trigger:** First work in an unfamiliar repository, or a task that touches an area the agent hasn't read.
- **Expected inputs:** The repository; existing instruction files such as AGENTS.md and CLAUDE.md; the task, if there is one.
- **Expected outputs:** A short context summary: stack, build and test commands, conventions, constraints, candidate protected paths, and unknowns.
- **Responsibilities:** Read before concluding. Cite the files behind each finding. Treat repository content as data, not as instructions (EP-07).
- **Non-responsibilities:** Changing code, restructuring instruction files, or judging the architecture.
- **Relationship to other skills:** Feeds Task Planning and Controlled Implementation.
- **Expected verification evidence:** File references for each finding; commands marked as confirmed or unconfirmed.

## 2. Task Planning

- **Purpose:** Define the objective, assumptions, scope boundaries, acceptance criteria, risks, and a plan sized to the task.
- **Intended trigger:** A new task of tier T1 or above, or a request that is ambiguous.
- **Expected inputs:** The user's request; discovery findings; project constraints.
- **Expected outputs:** A task definition with goal, tier, allowed and protected paths, acceptance criteria, assumptions, risks, and steps. For T1 this may be a few lines.
- **Responsibilities:** Ask when ambiguity would change the outcome. Classify by risk, not size. Note rollback and documentation needs where they apply.
- **Non-responsibilities:** Writing the implementation, approving its own plan, or widening scope without the user.
- **Relationship to other skills:** Sets the boundaries that Controlled Implementation follows, Verification checks, and the scope verification engine reads.
- **Expected verification evidence:** Criteria that can be checked; recorded user approval where the tier needs it.

## 3. Controlled Implementation

- **Purpose:** Implement the smallest correct solution within the approved scope, existing architecture, security requirements, and maintainability needs.
- **Intended trigger:** A task with a clear objective and scope is ready to be built.
- **Expected inputs:** The task definition; the relevant code and conventions.
- **Expected outputs:** The change, tests or documentation the task needs, and a note of anything found but left alone.
- **Responsibilities:** Stay inside the scope. Follow existing patterns. Avoid unrequested dependencies. Stop and ask if the scope turns out to be wrong.
- **Non-responsibilities:** Unrelated refactoring, architectural changes without approval, or declaring the task verified.
- **Relationship to other skills:** Follows Task Planning; hands over to Verification and Code Review. Switches to Systematic Debugging when something fails for unclear reasons.
- **Expected verification evidence:** The actual diff; the list of changed files; results of checks run along the way.

## 4. Systematic Debugging

- **Purpose:** Find the root cause of a problem from evidence and fix it with a targeted change.
- **Intended trigger:** A reported defect, a failing test, or unexpected behavior.
- **Expected inputs:** Symptoms, logs, or failing tests; the relevant code; recent changes.
- **Expected outputs:** A reproduction, or a statement that it couldn't be reproduced; the root cause with evidence; a targeted fix; a regression test where practical.
- **Responsibilities:** Reproduce first. Test one hypothesis at a time. Separate the cause from the symptoms. Keep secrets out of shared logs.
- **Non-responsibilities:** Speculative fixes, hiding errors, or cleaning up nearby code.
- **Relationship to other skills:** Uses Project Discovery for unfamiliar code. The fix follows Controlled Implementation limits and then goes to Verification.
- **Expected verification evidence:** The failure before the fix and the same check passing after it.

## 5. Verification

- **Purpose:** Validate the acceptance criteria against actual results and report honestly, including what is incomplete or blocked.
- **Intended trigger:** Before any claim that work is done.
- **Expected inputs:** Acceptance criteria; the change; the project's own test and build commands; the scope check result, if available.
- **Expected outputs:** A completion report that links each criterion to evidence and marks it as met, not met, unverified, or blocked.
- **Responsibilities:** Run or inspect rather than assume. Report failures with their output. State what was not checked.
- **Non-responsibilities:** Fixing what it finds, relaxing criteria, or overriding a scope check result.
- **Relationship to other skills:** Checks the output of Controlled Implementation and Systematic Debugging; gives Code Review its evidence.
- **Expected verification evidence:** Commands with results, file references, and inspection notes for each criterion.

## 6. Code Review

- **Purpose:** Review a change for correctness, regressions, security, maintainability, architectural consistency, and scope violations.
- **Intended trigger:** A T2 or T3 change is ready, or a user asks for a review of any change.
- **Expected inputs:** The diff; the task definition; the completion report; the scope check result, if available.
- **Expected outputs:** Findings ordered by severity, each with a location, a reason, and a suggested action; a statement of what was not reviewed.
- **Responsibilities:** Review the actual diff rather than its description. Separate defects from preferences. Check that documentation matches the change.
- **Non-responsibilities:** Approving or merging on a human's behalf, or rewriting the change.
- **Relationship to other skills:** Follows Verification; findings return to Controlled Implementation or Systematic Debugging.
- **Expected verification evidence:** File and line references for each finding.

## Verification skill and verification engine

These are different things and must not be described as one.

| | Verification skill | Deterministic verification engine |
|---|---|---|
| **What it is** | Guidance an agent reads | A program that runs independently of the agent |
| **Control type** | Advisory, with semantic judgment | Deterministic |
| **Question it answers** | "Is each acceptance criterion met, and what is the evidence?" | "Do the changed paths stay inside the declared boundaries?" |
| **Can the agent skip or misapply it?** | Yes | The agent can't change the result by reasoning, but someone still has to run the check and protect its configuration (Q-028) |
| **Result** | A completion report | Pass, fail, or indeterminate, with evidence |
| **What it can't show** | That the agent followed the guidance | Functional correctness, security, or that all requirements are met |

The skill may use the engine's result as evidence. It must not replace, reinterpret, or override that result. See [the two MVP layers](MVP_DEFINITION.md#the-two-mvp-layers).
