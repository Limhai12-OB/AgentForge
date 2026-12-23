# Research References

This is the single source list for AgentForge discovery documents. Other documents cite entries by their `REF-` identifier.

**Access date for every entry: 2026-12-21**, unless stated otherwise.

## How to read this list

- **Verified** means the source was fetched during discovery and the cited statement was read in it. License data comes from the GitHub repository API (`license.spdx_id`) or the project's README, as noted.
- **Not verified** means the source was referenced by another source but was not fetched or read directly.
- Statements here describe what the source said on the access date. Projects change. Re-verify before relying on a detail for an implementation decision.
- Nothing from these sources has been copied into AgentForge. See [Intellectual property](#intellectual-property-notes).

## Standards and agent instruction mechanisms

| ID | Source | URL | Status | License (verified via) |
|---|---|---|---|---|
| REF-001 | AGENTS.md (site) | <https://agents.md/> | Verified | — |
| REF-002 | AGENTS.md (repository) | <https://github.com/agentsmd/agents.md> | Verified (metadata) | MIT (GitHub API) |
| REF-003 | Agent Skills specification | <https://agentskills.io/specification> | Verified | — |
| REF-004 | Agent Skills (repository) | <https://github.com/agentskills/agentskills> | Verified (metadata) | Apache-2.0 (GitHub API) |
| REF-005 | Claude Code docs: memory and CLAUDE.md | <https://code.claude.com/docs/en/memory> | Verified | Documentation |
| REF-006 | Claude Code docs: skills | <https://code.claude.com/docs/en/skills> | Verified | Documentation |
| REF-007 | Claude Code docs: hooks | <https://code.claude.com/docs/en/hooks> | Verified (partial read; exit-code and blocking sections re-read in part on 2026-12-22) | Documentation |
| REF-008 | Codex docs: AGENTS.md | <https://learn.chatgpt.com/docs/agent-configuration/agents-md> (redirected from <https://developers.openai.com/codex/guides/agents-md>) | Verified | Documentation |
| REF-009 | Codex docs: Build skills | <https://learn.chatgpt.com/docs/build-skills> (redirected from <https://developers.openai.com/codex/skills>) | Verified: page read directly on 2026-12-22 | Documentation |
| REF-010 | OpenAI Codex (repository) | <https://github.com/openai/codex> | Verified (metadata) | Apache-2.0 (GitHub API) |
| REF-011 | Claude Code (repository) | <https://github.com/anthropics/claude-code> | Verified (metadata) | No SPDX license reported by GitHub API |
| REF-012 | Anthropic skills (repository) | <https://github.com/anthropics/skills> | Verified (README) | No repository-level SPDX license; README states many skills are Apache 2.0 |

## Workflow frameworks and instruction packs

| ID | Source | URL | Status | License (verified via) |
|---|---|---|---|---|
| REF-020 | GitHub Spec Kit | <https://github.com/github/spec-kit> | Verified (README, Claude and Codex integration docs) | MIT (GitHub API) |
| REF-021 | Spec Kit: Claude Code integration | <https://github.com/github/spec-kit/blob/main/docs/integrations/claude.md> | Verified | MIT (repository) |
| REF-022 | Spec Kit: Codex integration | <https://github.com/github/spec-kit/blob/main/docs/integrations/codex.md> | Verified | MIT (repository) |
| REF-023 | OpenSpec | <https://github.com/Fission-AI/OpenSpec> | Verified (README, supported-tools doc) | MIT (GitHub API) |
| REF-024 | Superpowers | <https://github.com/obra/superpowers> | Verified (README) | MIT (GitHub API) |
| REF-025 | Andrej Karpathy Skills | <https://github.com/multica-ai/andrej-karpathy-skills> (the GitHub API redirects the older `forrestchang/andrej-karpathy-skills` path here) | Verified (README, file listing) | README states MIT; GitHub API reports no license and no LICENSE file was in the repository root (API and file listing re-checked 2026-12-22). **License unverified** |
| REF-026 | Karpathy post cited by REF-025 | <https://x.com/karpathy/status/2015883857489522876> | **Not verified** (cited by REF-025 only) | — |

## Research, benchmarks, and engineering practice

| ID | Source | URL | Status | License |
|---|---|---|---|---|
| REF-040 | Jimenez et al., "SWE-bench: Can Language Models Resolve Real-World GitHub Issues?", ICLR 2024 | <https://arxiv.org/abs/2310.06770> | Verified (abstract page) | — |
| REF-041 | SWE-bench (repository) | <https://github.com/SWE-bench/SWE-bench> | Verified (metadata) | MIT (GitHub API) |
| REF-042 | SWE-bench site (variants: Verified, Lite, Multilingual, Multimodal) | <https://www.swebench.com/> | Verified (partial: page content truncated) | — |
| REF-043 | OpenAI, "Introducing SWE-bench Verified" | <https://openai.com/index/introducing-swe-bench-verified/> | Verified | — |
| REF-044 | METR, "Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity" (2025-07-10) | <https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/> | Verified. The page marks itself out of date and points to a February 2026 follow-up, which was **not** reviewed | — |
| REF-045 | Anthropic, "Effective context engineering for AI agents" (2025-09-29) | <https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents> | Verified | — |
| REF-046 | OpenAI, "Harness engineering: leveraging Codex in an agent-first world", Ryan Lopopolo (2026-02-11) | <https://openai.com/index/harness-engineering/> | Verified | — |

## Naming research

| ID | Source | URL | Status |
|---|---|---|---|
| REF-060 | GitHub repository search for `agentforge` in repository names | <https://api.github.com/search/repositories?q=agentforge+in:name&sort=stars> | Verified (2,031 results reported) |
| REF-061 | DataBassGit/AgentForge | <https://github.com/DataBassGit/AgentForge> | Verified (metadata: GPL-3.0, "Extensible AGI Framework") |
| REF-062 | MohitGoyal09/AgentForge | <https://github.com/MohitGoyal09/AgentForge> | Verified (metadata: MIT, describes itself as an "Open-source terminal AI coding-agent harness") |
| REF-063 | PyPI package `agentforge` | <https://pypi.org/project/agentforge/> | Verified (exists; summary "AI-driven task automation system", version 0.6.6). Re-checked 2026-12-22: unchanged |
| REF-064 | npm package `agentforge` | <https://registry.npmjs.org/agentforge> | Verified (registry returned "Not found" for the unscoped name). Re-checked 2026-12-22: same result |
| REF-065 | Salesforce, Agentforce general availability announcement | <https://www.salesforce.com/news/press-releases/2024/09/12/agentforce-general-availability-announcement/> | Verified via search results only; trademark status **not** researched |

## Intellectual property notes

- Reviewed again on 2026-12-22 for PROMPT-001.1: no third-party reuse was found or added.
- AgentForge documents are original. No text, instruction file, skill, or template from any source above was copied or adapted.
- Where AgentForge principles resemble ideas in other projects (for example, "evidence over claims" in REF-024 or "surgical changes" in REF-025), that is noted as **convergent inspiration**, not adaptation. See [Competitive landscape](../discovery/COMPETITIVE_LANDSCAPE.md#lessons-and-inspiration-record).
- Before any future adaptation of third-party material, the contributor must record the source, license, and required notices in this file and in the affected file. REF-025 needs particular care: its README and its repository metadata disagree about whether a license file exists.
- Documentation sites (REF-005 to REF-009, REF-045, REF-046) are cited for facts only. Their terms of use were not reviewed, so they must not be reproduced.

## GitHub repository state

| ID | Source | URL | Status |
|---|---|---|---|
| REF-070 | GitHub REST API: private vulnerability reporting state of this repository | <https://api.github.com/repos/Limhai12-OB/AgentForge/private-vulnerability-reporting> | Verified 2026-12-23 (`"enabled": true`). Earlier check on 2026-12-22: `"enabled": false` |

## Research not performed

Recorded in [Research foundation: limitations](../discovery/RESEARCH_FOUNDATION.md#research-limitations).
