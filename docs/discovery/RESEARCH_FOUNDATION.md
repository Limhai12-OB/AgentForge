# Research Foundation

This document summarizes the research basis for AgentForge, separates evidence from hypothesis, and records what was not researched. Project-by-project detail is in [Competitive landscape](COMPETITIVE_LANDSCAPE.md). Sources are in [Research references](../references/RESEARCH_REFERENCES.md).

## 1. Research method

- **Primary sources first.** Official documentation, original repositories, and the original paper were used. License data came from the GitHub repository API or README statements, and the source of each is noted.
- **Desk research** on 2026-12-21, with a few targeted re-checks on 2026-12-22. No interviews, surveys, or experiments were run.
- **No model evaluations** were executed, as this milestone requires.
- Any statement not directly supported by a fetched source is labelled **hypothesis**, **assumption**, or **proposal**.

## 2. Evidence by research area

| Area | What the evidence shows | Sources | Confidence |
|---|---|---|---|
| Agent instruction systems | Claude Code and Codex both load hierarchical Markdown instruction files and concatenate them. Both now read AGENTS.md, under conditions that differ by tool. Codex caps the combined size, 32 KiB by default. | REF-001, REF-005, REF-008 | High |
| Advisory vs. enforced controls | Claude Code docs state that CLAUDE.md is "context, not enforced configuration" and point to hooks and managed settings for enforcement. | REF-005, REF-007 | High |
| Reusable skills | A common SKILL.md format exists with progressive loading. Claude Code says it follows the standard; Codex docs say skills build on the same standard. | REF-003, REF-006, REF-009 | High |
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

Reviewed on 2026-12-22. Only RL-03 has new evidence that resolves it. **None of the open or deferred areas is claimed as reviewed, and none blocks requirements engineering.**

| ID | Limitation | Classification | Impact and rationale | Review point |
|---|---|---|---|---|
| RL-01 | No broader survey of open-source agent harnesses (for example SWE-agent, OpenHands, Aider) | Deferred with rationale | Differentiation claims may be incomplete. The MVP direction is approved as a hypothesis (A-003) and doesn't depend on this | Before any public comparative claim; Phase 2 at the latest |
| RL-02 | Source code of Spec Kit, OpenSpec, and Superpowers not reviewed, only READMEs and selected docs | Deferred with rationale | Their verification depth may be understated, so no claim is made that they lack a capability | Before any public comparative claim; Phase 4 at the latest |
| RL-03 | Codex skills page known only from a search summary | **Resolved** | The page was read directly on 2026-12-22 (REF-009). It confirms `.agents/skills` and the required `name` and `description`, and added C-011. Behavior is documented, not tested | Compatibility tests in Phase 5 |
| RL-04 | Karpathy post (REF-026) not verified | Deferred with rationale | No AgentForge claim depends on it. Attribute to REF-025 only | Only if the post is ever cited directly |
| RL-05 | METR follow-up study (February 2026) not reviewed | Deferred with rationale | Current productivity evidence is unknown; AgentForge makes no productivity claim | Phase 9 |
| RL-06 | No trademark search (USPTO or other registries) | **Blocking a later milestone** | The name is not cleared. This doesn't affect requirements | Before public promotion or package publishing; Phase 10 at the latest |
| RL-07 | No user research | Still open | Audience is approved, but user needs are assumptions (A-001, A-002) | PROMPT-002 (Q-008) |
| RL-08 | Claude Code hooks docs only partly read | Deferred with rationale | A further partial read on 2026-12-22 confirmed that blocking depends on the event. Hooks are P1, and the P0 scope check doesn't use them | Before any hook-based enforcement is specified (CAP-AI-06) |
| RL-09 | Academic literature on agent reliability beyond SWE-bench not surveyed | Deferred with rationale | Evaluation design may miss existing methods | Phase 9, before pre-registration |

**Scope verification feasibility** has not been researched or prototyped. It is assumed from the fact that Git reports changed paths. The hard cases are listed as Q-013 to Q-028.
