# Discovery Validation (PROMPT-001)

**First validated:** 2026-12-21 · **Reassessed:** 2026-12-22 (PROMPT-001.1) and 2026-12-23 (PROMPT-001.2) · **Not accepted.** Acceptance is the owner's decision (PD-009).

Sections 1 and 2 describe the original validation and are kept as a record. Section 3 has the original and reassessed results. The later checks are in [Discovery remediation](DISCOVERY_REMEDIATION.md#4-validation-performed).

## 1. Validation performed (2026-12-21)

| Check | Method | Result |
|---|---|---|
| Relative links and heading anchors | Throwaway local Python script (standard library only, not committed). It resolves every relative Markdown link and `#anchor` | All resolve (final run before commit) |
| Identifier cross-references | The same script confirms every referenced ID (PD, Q, R, A, C, P, U, S, EP, CAP, SM, REF, RL) is defined | No undefined IDs |
| Placeholders | Search for TODO, TBD, FIXME, "insert", lorem, XXX | None remaining |
| Secrets and private data | Search for credentials, key patterns, email addresses, local filesystem paths | None in file contents. The only address-like string is the public Git remote URL |
| Whitespace | `git diff --cached --check` | Clean |
| Change inventory | `git status --short`, `git diff --cached --stat` | Only milestone files staged |
| Application code | Inspection of the file list: Markdown, LICENSE, and `.gitignore` only | None present |
| Markdown linting | **Not performed.** No linter is installed, and none was installed for a documentation-only milestone | Limitation |
| External links | Checked during research (fetched on 2026-12-21). Not re-checked automatically | Limitation |

## 2. Manual review (2026-12-21)

- **Consistency of decision statuses:** Only PD-001 to PD-009 are APPROVED, and they match the owner's brief. The tagline is PROPOSED because the brief calls it "proposed." PD-014 is OPEN everywhere it appears.
- **Current vs. planned:** README, SECURITY, PROJECT_STATUS, and every discovery document state that nothing is implemented.
- **Unsupported claims:** Statements about other projects cite REF IDs. Problems are classified as observed or hypothesis. No benchmark numbers or improvement claims appear. The only numerical results quoted (SWE-bench task counts, METR study figures) come from their primary sources, with caveats.
- **Attribution:** All documents are original wording. Convergent ideas are recorded in [Competitive landscape: inspiration record](COMPETITIVE_LANDSCAPE.md#lessons-and-inspiration-record).
- **Duplication:** Each topic has one owning document, and others link to it. For example, the out-of-scope list lives only in [Product scope](PRODUCT_SCOPE.md), and sources live only in [Research references](../references/RESEARCH_REFERENCES.md).

## 3. Acceptance criteria results

| AC | Criterion | Original | Reassessed | Evidence |
|---|---|---|---|---|
| AC-001 | Confirmed project decisions accurately recorded | PASS | PASS | [Decision register](PRODUCT_DECISION_REGISTER.md) PD-001 to PD-009, plus the Checkpoint A decisions |
| AC-002 | Product vision and problem statement established | PASS | PASS | [Product vision](PRODUCT_VISION.md), [Problem statement](PROBLEM_STATEMENT.md) |
| AC-003 | Intended users and practical scenarios documented | PASS | PASS | [Target users](TARGET_USERS.md), [User scenarios](USER_SCENARIOS.md) (S-01 to S-09) |
| AC-004 | Competitive research source-backed or marked pending | PASS | PASS | [Competitive landscape](COMPETITIVE_LANDSCAPE.md), [References](../references/RESEARCH_REFERENCES.md). Gaps are explicitly pending in [Research limitations](RESEARCH_FOUNDATION.md#research-limitations) |
| AC-005 | Original engineering philosophy documented | PASS | PASS | [Engineering philosophy](ENGINEERING_PHILOSOPHY.md) |
| AC-006 | Preliminary capability map established | PASS | PASS | [Capability map](PRODUCT_CAPABILITY_MAP.md) |
| AC-007 | MVP boundaries and priorities proposed | PASS | PASS | [MVP definition](MVP_DEFINITION.md). The direction is now approved (PD-013, PD-014) |
| AC-008 | Research and evaluation strategy documented | PASS | PASS | [Evaluation strategy](EVALUATION_STRATEGY.md), [Success metrics](SUCCESS_METRICS.md) |
| AC-009 | Risks, assumptions, and constraints recorded | PASS | PASS | [Risk register](RISK_REGISTER.md), [Assumptions and constraints](ASSUMPTIONS_AND_CONSTRAINTS.md) |
| AC-010 | Approved and proposed decisions clearly separated | PASS | PASS | Separate sections in the [Decision register](PRODUCT_DECISION_REGISTER.md) |
| AC-011 | Unresolved owner decisions identified | PASS | PASS | [Open questions](OPEN_QUESTIONS.md) Q-001 to Q-029, separated into resolved, open, and deferred |
| AC-012 | Open-source foundation documentation established | PARTIAL | **PASS** | All files present. Copyright holder confirmed (PD-020). Private vulnerability reporting is enabled and verified (PD-022, REF-070), and SECURITY.md describes it |
| AC-013 | Roadmap and project status consistent | PASS | PASS | [Roadmap](../planning/DEVELOPMENT_ROADMAP.md), [Status](../planning/PROJECT_STATUS.md) |
| AC-014 | Documentation validation completed | PARTIAL | **PASS** | A Markdown linter was run and its structural findings fixed; link, ID, status, and privacy checks repeated ([details](DISCOVERY_REMEDIATION.md#4-validation-performed)) |
| AC-015 | No unauthorized application implementation | PASS | PASS | File inventory: documentation, LICENSE, and `.gitignore` only |
| AC-016 | No secrets or private information committed | PASS (file contents only) | **PASS** (contents and metadata) | The unpublished commit was amended to use the noreply address; every commit to be published was checked (PD-031) |
| AC-017 | External IP obligations respected | PASS | PASS | No third-party content copied. Licenses recorded. [IP notes](../references/RESEARCH_REFERENCES.md#intellectual-property-notes) |
| AC-018 | Repository ready for human review | PASS | PASS | Remediated baseline published (PD-032) and ready for final owner acceptance |

**Reassessed total:** 18 PASS. After PROMPT-001.1 it was 17 PASS and 1 PARTIAL (AC-012); that gap closed on 2026-12-23.

## 4. Known limitations

- Research limitations RL-01 to RL-09, except RL-03, which is resolved ([Research foundation](RESEARCH_FOUNDATION.md#research-limitations)).
- The name is not legally cleared (R-013).
- No user research. The audience is approved, but its needs and the scenarios are assumptions (A-001, A-002).
