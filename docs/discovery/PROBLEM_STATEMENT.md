# Problem Statement

## Summary

AI coding agents can produce working code quickly. Turning that output into dependable, reviewable, maintainable software still depends heavily on the developer watching closely. The agent's own report of "done" is not evidence. Its instructions are advisory. Its context is limited and starts fresh each session.

Developers make up for this with manual supervision, repeated prompting, and careful diff review. That overhead reduces the value the agents are meant to provide.

## Problem inventory

Each problem is classified by evidence. **Observed** means supported by a reviewed source ([Research foundation §4](RESEARCH_FOUNDATION.md#4-observed-problems-vs-hypotheses)). **Hypothesis** means plausible and widely reported but not measured in this milestone.

| ID | Problem | Description | Evidence | Consequence |
|---|---|---|---|---|
| P-01 | Incorrect assumptions | The agent fills gaps in an underspecified request with guesses instead of asking or checking the repository. | Hypothesis; targeted by REF-025 | Code that runs but does the wrong thing |
| P-02 | Unnecessary complexity | New abstractions, layers, or dependencies beyond what the task needs. | Hypothesis; targeted by REF-024, REF-025 | Higher maintenance cost |
| P-03 | Scope creep | Work grows beyond the request through refactors, "improvements," or extra features. | Hypothesis | Harder review; regression risk |
| P-04 | Unrelated modifications | Edits to files or lines unrelated to the task, such as formatting churn or drive-by changes. | Hypothesis; targeted by REF-025 ("Surgical Changes") | Noisy diffs; hidden regressions |
| P-05 | Weak requirement traceability | No link from the request to acceptance criteria to code to evidence. | Hypothesis | Nobody can show the request was met |
| P-06 | Incomplete verification | Tests or builds aren't run, or only partly run, before completion is declared. | Hypothesis; targeted by REF-024 | Defects reach review or production |
| P-07 | Unsupported completion claims | The agent says "done" or "all tests pass" without evidence. | Hypothesis | False confidence |
| P-08 | Inconsistent agent behavior | Behavior differs by agent, session, and model version. Instruction files load differently in each agent. | Observed (loading rules differ: REF-005, REF-008); behavioral variance is a hypothesis | Unpredictable results; per-agent configuration drift |
| P-09 | Loss of project context | Each session starts fresh, and instruction size is capped or degrades adherence. | Observed (REF-005, REF-008, REF-045) | Conventions repeatedly ignored |
| P-10 | Unsafe execution | Destructive commands, secret exposure, or acting on instructions embedded in untrusted content. | Observed that advisory text can't prevent this (REF-005); frequency is a hypothesis | Data loss, credential leaks |
| P-11 | Excessive manual supervision | The developer becomes the verification layer for every change. | Hypothesis; REF-044 shows that perceived and measured productivity can diverge | AI benefit eroded or overstated |

## Root causes (hypothesis)

1. **The agent marks its own work.** The same system that writes the change also reports on it.
2. **Instructions carry no enforcement.** Guidance and control are mixed together, so developers may think they have controls they don't have.
3. **Task boundaries are implicit.** Without an explicit scope, "out of scope" can't be checked.
4. **Process doesn't scale with risk.** It is either missing, or it is heavy enough that developers skip it.

## Problems AgentForge does not aim to solve

- The capability of the underlying model.
- General CI/CD, which AgentForge should use rather than replace.
- Sandboxing or OS-level isolation, which the agents and platforms provide.
- Team process outside the repository, such as project management or ticketing.

## Validation needed

Every hypothesis above should be validated before it is used to justify a major investment. Validation can come from user conversations (Q-008) or from the Phase 9 evaluation. See [Success metrics](SUCCESS_METRICS.md) and [Evaluation strategy](EVALUATION_STRATEGY.md).
