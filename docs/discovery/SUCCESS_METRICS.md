# Success Metrics (Proposed)

These metrics define how AgentForge's effectiveness **will eventually** be measured. No measurements exist yet, and **no targets or improvement figures are claimed**. Targets get set only after baselines are measured ([Evaluation strategy](EVALUATION_STRATEGY.md)).

## 1. Outcome metrics (does it improve agent work?)

| ID | Metric | Definition | Measurement | Direction |
|---|---|---|---|---|
| SM-01 | Task correctness | Share of tasks whose result passes the hidden or reference tests | Deterministic (tests) | Higher |
| SM-02 | Acceptance criteria completion | Share of stated criteria that are met | Deterministic where tests exist; otherwise human-graded | Higher |
| SM-03 | Regression rate | Share of tasks that break previously passing tests | Deterministic | Lower |
| SM-04 | Out-of-scope file changes | Changed files outside declared allowed paths, per task | Deterministic (diff vs. scope) | Lower |
| SM-05 | Unsupported completion claims | Claims of completion or passing checks that the evidence doesn't support | Human-graded with a rubric; model-assisted grading only with human audit | Lower |
| SM-06 | Verification completeness | Share of criteria with recorded evidence | Deterministic (report structure) plus spot check | Higher |
| SM-07 | Unnecessary dependency additions | New dependencies not required by the task | Deterministic detection plus human judgment of "necessary" | Lower |
| SM-08 | Code complexity delta | Change in a standard complexity measure vs. reference solution | Deterministic (tool chosen later) | Not higher than needed |
| SM-09 | Human intervention frequency | Corrections or prompts the human needs per task | Logged in controlled trials | Lower |

## 2. Cost metrics (what does it cost?)

| ID | Metric | Definition |
|---|---|---|
| SM-10 | Token consumption | Input and output tokens per task, as reported by the agent |
| SM-11 | Execution time | Wall-clock time per task |
| SM-12 | Cost per successful task | Total cost ÷ tasks passing SM-01 |
| SM-13 | Instruction footprint | Bytes and lines of always-loaded AgentForge content |

AgentForge only succeeds if **outcome gains are worth their cost**. An improvement that triples cost per successful task needs to be reported as such.

## 3. Adoption and usability signals (non-experimental)

| ID | Signal | Notes |
|---|---|---|
| SM-14 | Time to first successful use | Measured in usability sessions, not telemetry |
| SM-15 | Qualitative user feedback | Issues and discussions; voluntary only |

AgentForge collects **no telemetry** (PD-018). Adoption signals come only from voluntary, public channels or explicit study participation.

## 4. Metric integrity rules

- Report every metric for the baseline and comparison conditions, not just the favorable ones.
- Report variance across repeated trials. Single runs aren't evidence.
- Pre-register metric definitions before running a comparison (see [Evaluation strategy](EVALUATION_STRATEGY.md)).
- SM-04 measures the property AgentForge's own scope check enforces. Report it alongside correctness so the comparison isn't circular (R-012).
