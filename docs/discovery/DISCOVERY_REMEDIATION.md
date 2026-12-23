# Discovery Remediation (PROMPT-001.1 and PROMPT-001.2)

**Remediated:** 2026-12-22 · **Closed out:** 2026-12-23 · **Milestone status:** READY FOR FINAL OWNER ACCEPTANCE. **Not accepted.** Acceptance is the owner's decision (PD-009).

This record covers what changed after PROMPT-001 and why. The reassessed PROMPT-001 criteria are in [Discovery validation](DISCOVERY_VALIDATION.md).

## 1. Checkpoint A decisions

| Ref | Owner decision | Recorded in | Outcome |
|---|---|---|---|
| A1 | Keep the AgentForge name; acknowledge conflicts; no clearance claim | PD-001, PD-007, PD-024 | Done |
| A2 | Skills plus deterministic, read-only scope verification as P0 | PD-013, PD-014 | Done |
| A3 | Primary audience | PD-012 | Done |
| A4 | Copyright holder `Limhai12-OB` | PD-020 | Done; `LICENSE` already had this text |
| A5 | Six initial skills | PD-030 | Done ([Skill portfolio](SKILL_PORTFOLIO.md)) |
| A6 | Enable private vulnerability reporting | PD-022 | Done: enabled by the owner, verified 2026-12-23 |
| A7 | Noreply identity; rewrite the unpublished commit | PD-031 | Done |
| A8 | Publish the validated baseline | PD-032 | Done: published 2026-12-22 in commit `99306a2` |

## 2. Independent review findings

These IDs come from the owner's independent review of PROMPT-001. The definitions weren't in the repository during PROMPT-001.1, so that milestone's completion report used an inferred mapping. **This table replaces it.**

| ID | Finding | Resolution | What remains | Status |
|---|---|---|---|---|
| AF-001 | AgentForge naming conflicts | Name kept and conflicts documented (PD-001, PD-024) | The name is **not** legally cleared. Trademark, discoverability, and package naming are open (R-013, RL-06, PD-025) | Accepted risk |
| AF-002 | A skills-only MVP lacks differentiation | Deterministic, read-only scope verification approved as P0 (PD-013, PD-014) | Differentiation is still a hypothesis (A-003, R-017). Detailed semantics are open (Q-013 to Q-028) | Resolved by decision |
| AF-003 | Personal email in Git commit metadata | Unpublished commit amended with the verified noreply address; file contents unchanged (PD-031) | Fresh clones need the local setting again | Resolved |
| AF-004 | Copyright holder unconfirmed | `Limhai12-OB` confirmed (PD-020) | Nothing | Resolved |
| AF-005 | Private vulnerability reporting pending | Enabled by the owner; verified 2026-12-23 (PD-022, REF-070) | Check again before the first release | Resolved |
| AF-006 | Research gaps | All nine gaps classified; RL-03 resolved with evidence ([Research limitations](RESEARCH_FOUNDATION.md#research-limitations)) | Eight gaps are **not** researched: RL-07 is open, RL-06 blocks a later milestone, and the rest are deferred | Managed; not closed |
| AF-007 | Markdown validation incomplete | Linter run and structural findings fixed (section 4) | Two style rules are disabled | Resolved |

The audience (PD-012) and the skill set (PD-030) were also unconfirmed after PROMPT-001. They were settled at Checkpoint A and are not part of the AF list.

## 3. New facts found

- **Codex skill selection.** From Codex CLI 0.176.0, implicit selection uses skill names by default (REF-009). This is recorded as C-011 and affects skill identifiers (Q-029).
- **Skill name overlap.** Superpowers already uses `systematic-debugging` (REF-024). This is recorded as R-018.

## Private vulnerability reporting history

- **2026-12-22:** GitHub's API returned `"enabled": false`. PROMPT-001.1 could not change the setting, because no authenticated GitHub session with admin rights was available. RAC-008 was BLOCKED and AC-012 was PARTIAL.
- **2026-12-23:** the owner had enabled the setting. The same API returned `"enabled": true`, which closed both criteria.

Anyone can repeat the check:

```bash
curl -s https://api.github.com/repos/Limhai12-OB/AgentForge/private-vulnerability-reporting
```

The check confirms the setting. No test report was submitted.

## 4. Validation performed

Run on 2026-12-22 and repeated on 2026-12-23 for the closure changes. The license text and ignore rules were not touched after the first run.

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

**Limits:** external links were not checked automatically. Statements about other projects were not re-verified, except where a later date than 2026-12-21 is given. The secret search uses patterns, so it can't prove that nothing sensitive exists.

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
| RAC-008 | Private vulnerability reporting enabled and verified | PASS | GitHub's API returned `"enabled": true` on 2026-12-23 (REF-070). BLOCKED on 2026-12-22 |
| RAC-009 | Repository-local email uses the verified noreply address | PASS | Matches the account ID and login from GitHub's public API; SSH authentication confirmed the same account |
| RAC-010 | Personal email absent from commits to be published | PASS | Author and committer of every commit checked, and checked again before pushing |
| RAC-011 | No credentials or unintended private information | PASS | Section 4 |
| RAC-012 | Research limits and naming uncertainty transparent | PASS | [Research limitations](RESEARCH_FOUNDATION.md#research-limitations) |
| RAC-013 | Consistency and quality validation completed | PASS | Section 4 |
| RAC-014 | No unauthorized implementation or unrelated changes | PASS | Markdown changes only |
| RAC-015 | Original criteria reassessed | PASS | [Discovery validation](DISCOVERY_VALIDATION.md#3-acceptance-criteria-results) |
| RAC-016 | Baseline committed and pushed | PASS | Commit `99306a2` pushed on 2026-12-22 without force. The closure commit can't record its own push; see the PROMPT-001.2 completion report |
| RAC-017 | Remote and local commits match | PASS | `HEAD` and `origin/main` both at `99306a2` when checked on 2026-12-23. The closure commit is covered in its completion report |
| RAC-018 | Ready for independent owner review | PASS | The published baseline has no open mandatory criterion |

**Total:** 18 PASS. After PROMPT-001.1, RAC-008 was BLOCKED.
