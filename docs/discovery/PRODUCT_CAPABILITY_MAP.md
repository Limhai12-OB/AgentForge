# Product Capability Map

This is a conceptual map of what AgentForge may eventually provide. **Nothing here is implemented.** Being listed here doesn't put a capability in the first release.

Priority key, defined in [MVP definition](MVP_DEFINITION.md#priority-definitions): **P0** first usable release · **P1** important next · **P2** long-term · **OOS** out of scope for now.
Control type key ([Engineering philosophy §3](ENGINEERING_PHILOSOPHY.md#3-control-types)): **ADV** advisory · **DET** deterministic · **HUM** human approval · **SEM** semantic judgment.

## 1. Behavioral guidance

| ID | Capability | Control | Priority |
|---|---|---|---|
| CAP-BG-01 | Engineering principles (constitution core) | ADV | P0 |
| CAP-BG-02 | Agent instructions delivered through AGENTS.md / CLAUDE.md | ADV | P0 |
| CAP-BG-03 | Project-specific rules layered above AgentForge defaults | ADV | P0 |
| CAP-BG-04 | Simplicity and scope-discipline guidance | ADV | P0 |
| CAP-BG-05 | Proportionality tiers (T0–T3) | ADV + HUM | P0 |

## 2. Skills framework

Skills follow the Agent Skills format (REF-003), so one source can serve both agents. The P0 set is approved (PD-030) and described in [Skill portfolio](SKILL_PORTFOLIO.md).

| ID | Skill | Control | Priority |
|---|---|---|---|
| CAP-SK-01 | Project discovery | ADV / SEM | P0 |
| CAP-SK-02 | Requirements analysis (task definition) | ADV / SEM | P0, as part of CAP-SK-03 (not a separate skill) |
| CAP-SK-03 | Task planning | ADV / SEM | P0 |
| CAP-SK-04 | Controlled implementation | ADV | P0 |
| CAP-SK-05 | Systematic debugging (reproduce → root cause → minimal fix) | ADV | P0 |
| CAP-SK-06 | Testing | ADV | P0 as part of CAP-SK-04, CAP-SK-05, and CAP-SK-10; separate skill not planned |
| CAP-SK-07 | Code review | SEM | P0 |
| CAP-SK-08 | Security review | SEM | P0 concerns inside CAP-SK-04 and CAP-SK-07; separate skill P1 at the earliest |
| CAP-SK-09 | Documentation | ADV | P0 concerns inside CAP-SK-03, CAP-SK-04, and CAP-SK-07; separate skill P1 at the earliest |
| CAP-SK-10 | Verification | ADV / SEM | P0 |

The bias is toward **fewer, higher-quality skills**. The Verification *skill* (CAP-SK-10) is guidance; the verification *engine* (CAP-VF) is a mechanical check.

## 3. Agent integrations

| ID | Capability | Priority |
|---|---|---|
| CAP-AI-01 | Claude Code integration: CLAUDE.md layering and `.claude/skills/` placement | P0 |
| CAP-AI-02 | Codex integration: AGENTS.md and `.agents/skills/` placement within `project_doc_max_bytes` | P0 |
| CAP-AI-03 | Shared, agent-independent instruction and skill source | P0 |
| CAP-AI-04 | Agent-specific configuration kept to a thin layer | P0 |
| CAP-AI-05 | Compatibility validation: skill frontmatter, instruction size, placement | P0 (basic) / P1 (automated) |
| CAP-AI-06 | Optional agent-native enforcement, such as Claude Code hooks | P1 |
| CAP-AI-07 | Additional agents | P2 |

## 4. Project context

| ID | Capability | Priority |
|---|---|---|
| CAP-PC-01 | Repository discovery: structure, stack, commands (skill-driven) | P0 (skill) / P1 (tool) |
| CAP-PC-02 | Technology detection (deterministic) | P1 |
| CAP-PC-03 | Recording existing conventions | P1 |
| CAP-PC-04 | Architecture documentation support | P2 |
| CAP-PC-05 | Project constraints (protected paths, forbidden operations) | P0 (declared) |

## 5. Workflow management

| ID | Capability | Priority |
|---|---|---|
| CAP-WF-01 | Task definition format: goal, tier, allowed and protected paths | P0 |
| CAP-WF-02 | Scope definition | P0 |
| CAP-WF-03 | Acceptance criteria | P0 |
| CAP-WF-04 | Implementation checkpoints (T2+) | P1 |
| CAP-WF-05 | Verification step | P0 |
| CAP-WF-06 | Completion report: criterion → evidence | P0 |

## 6. Verification

The scope check (CAP-VF-01 to CAP-VF-03 and CAP-VF-09) is approved as P0 (PD-014). It is read-only: it detects violations and does not prevent writes.

| ID | Capability | Control | Priority |
|---|---|---|---|
| CAP-VF-01 | Git change inspection (changed paths, stats) | DET | **P0** |
| CAP-VF-02 | Allowed-path validation and out-of-scope identification | DET | **P0** |
| CAP-VF-03 | Protected-path detection | DET | **P0** |
| CAP-VF-04 | Test execution using the project's own command | DET | P1 |
| CAP-VF-05 | Build verification | DET | P1 |
| CAP-VF-06 | Evidence collection into a report (tests, builds) | DET | P1 |
| CAP-VF-07 | Quality gate report (pass/fail summary) | DET | P1 |
| CAP-VF-08 | Dependency-change detection (new lockfile entries) | DET | P2 |
| CAP-VF-09 | Scope result: pass, fail, or indeterminate, with machine-consumable status and human-readable evidence | DET | **P0** |

## 7. Governance

| ID | Capability | Control | Priority |
|---|---|---|---|
| CAP-GV-01 | Human approval boundaries by tier | HUM | P0 (documented) |
| CAP-GV-02 | Sensitive operation policy (destructive, outward-facing, secrets) | ADV (P0) / DET via agent hooks (P1) | P0 / P1 |
| CAP-GV-03 | Configuration ownership (AgentForge vs. project content) | ADV | P0 |
| CAP-GV-04 | Exception handling (recorded overrides) | HUM | P1 |
| CAP-GV-05 | Auditability (local, file-based records) | DET | P2 |

## 8. Evaluation

| ID | Capability | Priority |
|---|---|---|
| CAP-EV-01 | Reproducible benchmark tasks | P1 (design) / P2 (suite) |
| CAP-EV-02 | Baseline comparisons | P2 |
| CAP-EV-03 | Reliability measurement | P2 |
| CAP-EV-04 | Cost and overhead measurement | P2 |
| CAP-EV-05 | Regression measurement across AgentForge versions | P2 |

## 9. Capability dependencies

```text
Behavioral guidance ──► Skills ──► Agent integrations
        │                  │
        ▼                  ▼
  Workflow (task definition, scope, criteria) ──► Verification ──► Evaluation
        ▲
  Project context
```

Verification depends on a declared scope (CAP-WF-02). Evaluation depends on stable verification output. That is why the task definition format and the scope check are both P0.
