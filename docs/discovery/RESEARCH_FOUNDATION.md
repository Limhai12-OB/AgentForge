# Research Foundation

This document summarizes the research basis for AgentForge, separates evidence from hypothesis, and records what was not researched. Project-by-project detail is in [Competitive landscape](COMPETITIVE_LANDSCAPE.md). Sources are in [Research references](../references/RESEARCH_REFERENCES.md).

## 1. Research method

- **Primary sources first.** Official documentation, original repositories, and the original paper were used. License data came from the GitHub repository API or README statements, and the source of each is noted.
- **Single-session desk research** on 2026-12-21. No interviews, surveys, or experiments were run.
- **No model evaluations** were executed, as this milestone requires.
- Any statement not directly supported by a fetched source is labelled **hypothesis**, **assumption**, or **proposal**.

## 2. Evidence by research area

| Area | What the evidence shows | Sources | Confidence |
|---|---|---|---|
| Agent instruction systems | Claude Code and Codex both load hierarchical Markdown instruction files and concatenate them. Both now read AGENTS.md, under conditions that differ by tool. Codex caps the combined size, 32 KiB by default. | REF-001, REF-005, REF-008 | High |
| Advisory vs. enforced controls | Claude Code docs state that CLAUDE.md is "context, not enforced configuration" and point to hooks and managed settings for enforcement. | REF-005, REF-007 | High |
| Reusable skills | A common SKILL.md format exists with progressive loading. Claude Code says it follows the standard; Codex uses the same file shape. | REF-003, REF-006, REF-009 | High (Codex: medium, summary only) |
| Specification-driven development | At least two maintained MIT-licensed frameworks provide spec→plan→implement workflows for both Claude Code and Codex. | REF-020 to REF-023 | High |
| Skills frameworks | Superpowers offers a full skills-based workflow, including a verification skill, for Claude Code and Codex. | REF-024 | High |
| Harness and context engineering | Two vendor engineering posts recommend short, map-like instruction files, on-demand context, and mechanical enforcement. | REF-045, REF-046 | Medium (practitioner reports, not controlled studies) |
| Agent evaluation | SWE-bench measures issue resolution with test-based checks. Its Verified subset shows that task specification and test quality strongly affect validity. | REF-040, REF-043 | High |
| Developer productivity with AI | One RCT (16 developers, 246 issues, early-2025 tools) found a 19% slowdown, while developers believed they had been sped up. The authors list substantial caveats, and the page marks itself out of date. | REF-044 | Medium. Shows that **perceived** and **measured** effects can diverge. Does not establish current effects. |

## 3. Implications for AgentForge

1. **Don't invent instruction or skill formats.** AGENTS.md and Agent Skills already reach both target agents.
2. **Instruction size is a constraint.** Codex truncates instructions at a byte cap; Claude Code recommends files under 200 lines. AgentForge content must be compact and loaded progressively.
3. **Advisory content can't be presented as a control.** The vendor docs say so directly.
4. **The open gap is verification, not guidance.** Existing frameworks supply guidance and workflow. The reviewed sources did not show agent-independent, deterministic checking of the resulting change. This is a gap in *the sources reviewed*, not proof of a market gap.
5. **Effectiveness has to be measured, not asserted.** REF-044 shows that developers' perceptions can be wrong, so AgentForge must not rely on self-reported benefit.

## 4. Observed problems vs. hypotheses

| Statement | Classification |
|---|---|
| Instruction files are advisory and agents may not follow them | **Observed:** stated in vendor documentation (REF-005) |
| Instruction volume competes with task context | **Observed** as practitioner guidance (REF-045, REF-046) |
| Benchmark validity depends on task specification and test quality | **Observed** (REF-043) |
| Agents make unrequested, out-of-scope changes often enough to matter | **Hypothesis.** Widely reported anecdotally; motivates REF-025; not measured here |
| Agents claim completion without adequate verification | **Hypothesis.** Motivates "verification-before-completion" in REF-024; not measured here |
| Deterministic scope checks reduce out-of-scope changes | **Hypothesis.** To be tested in Phase 9 |
| A harness improves reliability without changing the model | **Primary research question.** Unanswered |

## Research limitations

These areas are **pending**. None of them is claimed as reviewed.

| ID | Limitation | Effect |
|---|---|---|
| RL-01 | No broader survey of open-source agent harnesses (for example SWE-agent, OpenHands, Aider) | The differentiation claims may be incomplete |
| RL-02 | Source code of Spec Kit, OpenSpec, and Superpowers not reviewed, only READMEs and selected docs | Verification depth in these projects may be understated |
| RL-03 | Codex skills page known only from a search summary | Codex skill details must be re-verified before Phase 5 |
| RL-04 | Karpathy post (REF-026) not verified | Attribute to REF-025 only |
| RL-05 | METR follow-up study (February 2026) not reviewed | Current productivity evidence unknown |
| RL-06 | No trademark search (USPTO or other registries) | The name is not cleared |
| RL-07 | No user research | Target users and jobs-to-be-done are assumptions |
| RL-08 | Only the first part of the Claude Code hooks docs was read | Hook capability details must be re-verified before Phase 7 |
| RL-09 | Academic literature on agent reliability beyond SWE-bench not surveyed | Evaluation design may miss existing methods |
