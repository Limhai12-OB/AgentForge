# Discovery Remediation (PROMPT-001.1)

**Date:** 2026-12-22 · **Milestone status:** PARTIALLY COMPLETE, awaiting owner review. **Not accepted.** Acceptance is the owner's decision (PD-009).

This record covers what changed after PROMPT-001 and why. The reassessed PROMPT-001 criteria are in [Discovery validation](DISCOVERY_VALIDATION.md).

## 1. Checkpoint A decisions

| Ref | Owner decision | Recorded in | Outcome |
|---|---|---|---|
| A1 | Keep the AgentForge name; acknowledge conflicts; no clearance claim | PD-001, PD-007, PD-024 | Done |
| A2 | Skills plus deterministic, read-only scope verification as P0 | PD-013, PD-014 | Done |
| A3 | Primary audience | PD-012 | Done |
| A4 | Copyright holder `Limhai12-OB` | PD-020 | Done; `LICENSE` already had this text |
| A5 | Six initial skills | PD-030 | Done ([Skill portfolio](SKILL_PORTFOLIO.md)) |
| A6 | Enable private vulnerability reporting | PD-022 | **Blocked:** see the manual step below |
| A7 | Noreply identity; rewrite the unpublished commit | PD-031 | Done |
| A8 | Publish the validated baseline | PD-032 | Follows this commit; the result is in the completion report |

## 2. Findings and resolutions

| Finding from PROMPT-001 | Resolution | What remains |
|---|---|---|
| MVP scope undecided | Two-layer MVP approved and documented | Detailed semantics (Q-013 to Q-028) |
| Audience and skill set unconfirmed | Approved and documented | User needs are unvalidated (RL-07) |
| Copyright holder unconfirmed | Confirmed | Nothing |
| Naming conflicts without a response | Name kept; conflicts documented | Trademark and package naming (R-013, RL-06) |
| Security reporting channel unconfirmed | Checked: disabled. Enabling is authorized | Owner action |
| No Markdown linter was run | Linter run without adding a project dependency | Two style rules are disabled (section 4) |
| Personal email in the metadata of the unpublished commit | Commit amended with the verified noreply address; file contents unchanged | Fresh clones need the local setting again |

## 3. New facts found

- **Codex skill selection.** From Codex CLI 0.176.0, implicit selection uses skill names by default (REF-009). This is recorded as C-011 and affects skill identifiers (Q-029).
- **Skill name overlap.** Superpowers already uses `systematic-debugging` (REF-024). This is recorded as R-018.

## Manual step: private vulnerability reporting

**Blocker:** changing this setting needs an authenticated GitHub session with admin rights. The GitHub CLI is not installed on the machine used, and no authenticated browser session was available. SSH access can push commits but can't change settings.

**In the browser:**

1. Open the repository on GitHub and select **Settings**.
2. Open the security section of the sidebar (labelled **Advanced Security** or **Code security**).
3. Next to **Private vulnerability reporting**, select **Enable**.

**Or with an authenticated GitHub CLI:**

```bash
gh api --method PUT repos/Limhai12-OB/AgentForge/private-vulnerability-reporting
```

**Then verify.** No authentication is needed for a public repository:

```bash
curl -s https://api.github.com/repos/Limhai12-OB/AgentForge/private-vulnerability-reporting
```

The expected result is `"enabled": true`. After that, update `SECURITY.md`, PD-022, Q-006, REF-070, [Project status](../planning/PROJECT_STATUS.md), and RAC-008.

## 4. Validation performed

| Check | Method | Result |
|---|---|---|
| Markdown structure | `markdownlint-cli2` 0.25.0, run through `npx` outside the repository; nothing was added to the project | Structural findings fixed; 0 remaining |
| Disabled lint rules | MD013 (line length) and MD060 (table pipe spacing) | Style only; they don't affect rendering |
| Relative links and anchors | Throwaway script, not committed | All resolve |
| Identifiers | Same script: every referenced ID is defined, none is defined twice, and AC and RAC numbering is complete | Pass |
| Decision status consistency | Same script compares the summary table with each decision entry; other documents reviewed by hand | Pass |
| Placeholders | Search for common placeholder markers | None |
| Secrets and personal data | Search for credential patterns, email addresses, and local filesystem paths | None; the only address-like string is the public Git remote |
| License text | Compared with the standard MIT wording | Matches |
| Ignore rules | `git check-ignore` on sample paths | Secrets and local settings ignored; shared agent files and skills not ignored |
| Whitespace and scope of changes | `git diff --check`; file list review | Clean; documentation only |

**Limits:** external links were not checked automatically. Statements about other projects were not re-verified, except where a 2026-12-22 date is given. The secret search uses patterns, so it can't prove that nothing sensitive exists.

## 5. Remediation acceptance criteria

| ID | Criterion | Result | Evidence |
|---|---|---|---|
| RAC-001 | All eight Checkpoint A decisions recorded | PASS | [Decision register](PRODUCT_DECISION_REGISTER.md#checkpoint-a-changes) |
| RAC-002 | Identity retained; naming risks documented | PASS | PD-024, R-013, [naming findings](COMPETITIVE_LANDSCAPE.md#5-naming-findings) |
| RAC-003 | Scope verification consistently P0 | PASS | PD-014, [MVP definition](MVP_DEFINITION.md), [Capability map](PRODUCT_CAPABILITY_MAP.md#6-verification) |
| RAC-004 | Six approved skills documented | PASS | [Skill portfolio](SKILL_PORTFOLIO.md) |
| RAC-005 | Primary audience consistent | PASS | PD-012, [Target users](TARGET_USERS.md), README |
| RAC-006 | Advisory and deterministic layers distinguished | PASS | [The two MVP layers](MVP_DEFINITION.md#the-two-mvp-layers) |
| RAC-007 | MIT copyright holder established | PASS | `LICENSE`, PD-020 |
| RAC-008 | Private vulnerability reporting enabled and verified | **BLOCKED** | GitHub's API reported `"enabled": false` (REF-070) |
| RAC-009 | Repository-local email uses the verified noreply address | PASS | Matches the account ID and login from GitHub's public API; SSH authentication confirmed the same account |
| RAC-010 | Personal email absent from commits to be published | PASS | Author and committer of every commit checked, and checked again before pushing |
| RAC-011 | No credentials or unintended private information | PASS | Section 4 |
| RAC-012 | Research limits and naming uncertainty transparent | PASS | [Research limitations](RESEARCH_FOUNDATION.md#research-limitations) |
| RAC-013 | Consistency and quality validation completed | PASS | Section 4 |
| RAC-014 | No unauthorized implementation or unrelated changes | PASS | Markdown changes only |
| RAC-015 | Original criteria reassessed | PASS | [Discovery validation](DISCOVERY_VALIDATION.md#3-acceptance-criteria-results) |
| RAC-016 | Baseline committed and pushed | After commit | Can't be recorded inside the commit itself; see the completion report |
| RAC-017 | Remote and local commits match | After commit | See the completion report |
| RAC-018 | Ready for independent owner review | PASS | The baseline is reviewable; RAC-008 is disclosed as open |
