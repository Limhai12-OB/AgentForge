# Evaluation Strategy (Proposed)

**Status: design only.** No evaluation has been run. No results exist. Running it is a Phase 9 activity and needs owner approval because of its cost (PD-026).

## 1. Research question

> **RQ-1:** Can a structured software engineering harness improve AI coding agent reliability without modifying the underlying language model?

Sub-questions:

- **RQ-1a:** Does AgentForge reduce out-of-scope changes (SM-04) and unsupported completion claims (SM-05) without reducing task correctness (SM-01)?
- **RQ-1b:** What does it cost in tokens, time, and money per successful task (SM-10 to SM-12)?
- **RQ-1c:** Do the effects hold across agents (Claude Code and Codex) and across task tiers (T0–T3)?

## 2. Hypotheses (to be pre-registered before trials)

- **H1:** The AgentForge condition shows fewer out-of-scope file changes than the baseline.
- **H2:** The AgentForge condition shows fewer unsupported completion claims than the baseline.
- **H3:** Task correctness under AgentForge is not lower than baseline (a non-inferiority test).
- **H4:** The overhead of the AgentForge condition is measurable and reported. No direction is assumed.

## 3. Conditions

| Condition | Description |
|---|---|
| **C0 Baseline** | Agent with no added instructions beyond a minimal neutral AGENTS.md describing how to run tests |
| **C1 Existing framework** | Agent with one relevant existing framework installed as documented, for example Superpowers (REF-024) or Spec Kit (REF-020). Choice to be justified and recorded |
| **C2 AgentForge** | Agent with AgentForge installed as documented |
| *C2a (optional ablation)* | AgentForge advisory content only, without deterministic checks. Isolates the value of the checks |

C1 must be configured in good faith according to its own documentation. The comparison must not use a deliberately weakened competitor (R-012).

## 4. Task set

- **Source options:**
  - A curated subset of SWE-bench Verified (REF-043), for its human-screened specifications and Docker harness.
  - Plus purpose-built tasks that exercise scope discipline, which SWE-bench doesn't measure (for example tasks with tempting nearby refactors, or protected files).
- **Tier coverage:** tasks across T0–T3.
- **Each task specifies:** repository and commit, task text, allowed and protected paths, acceptance criteria, hidden reference tests, and a reference solution.
- **Contamination note:** public benchmark tasks may be in model training data. Purpose-built, unpublished tasks reduce this risk.

## 5. Experimental controls

| Control | Requirement |
|---|---|
| Model and model version | Fixed and recorded exactly for each run |
| Agent and agent version | Fixed and recorded (Claude Code and Codex versions) |
| Repository baseline | Fixed commit; clean working tree; same dependencies |
| Task specification | Identical text across conditions, except for the condition's own installed content |
| Tool permissions | Identical permission and sandbox settings across conditions |
| Token and time budgets | Identical caps; budget exhaustion counts as failure |
| Evaluation criteria | Pre-registered; hidden tests and rubrics fixed before runs |
| Repeated trials | Several runs per task-condition pair, because agent runs are nondeterministic. Count set by power analysis in Phase 9 |
| Order and environment | Randomized run order; isolated environments; no shared state between runs |
| Grading | Deterministic where possible. Human grading blinded to condition where feasible. Any model-based grading audited by humans |

## 6. Reproducibility requirements

- Publish the task set (or its generation method), harness configuration, AgentForge version, and analysis scripts.
- Record raw run logs, diffs, and reports, with secrets redacted.
- Report all runs, including failures and aborted runs, with reasons.
- Report uncertainty, such as confidence intervals, not only point estimates.

## 7. Threats to validity

| Threat | Mitigation |
|---|---|
| Benchmark bias toward AgentForge's strengths | Include standard correctness tasks; report SM-01 alongside SM-04 |
| Circular metric (AgentForge checks what it is measured on) | Ablation C2a; correctness as a primary outcome |
| Vendor or model drift during the study | Fix versions; run conditions in an interleaved schedule |
| Small samples | Power analysis; repeated trials |
| Experimenter bias | Pre-registration; blinded grading |
| Generalization | Report scope limits: languages, repository types, agents |

## 8. Before Phase 9

A small, low-cost **pilot** (a few tasks with few repetitions) may be proposed earlier to test the harness itself. It still needs owner approval, and pilot data must not be reported as an effectiveness result.
