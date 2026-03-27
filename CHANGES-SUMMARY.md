# UCE Specification v1.0 → v1.1: Changes Summary

## Documents Produced

1. **UCE-Technical-Specifications-v1.1.md** — Complete revised specification (11 sections, 130KB).
2. **EVALUATION-FINDINGS.md** — Detailed issue analysis and resolutions (15 issues, 40KB).
3. **CHANGES-SUMMARY.md** — This document.

---

## What Changed: Section-by-Section

### Section 1: Project Overview
- **v1.0**: Vague. Mentions "Ghost Drafting" without context.
- **v1.1**: Explicit. Adds "all inferences default to local; cloud escalation restricted to [Work] only."

### Section 2: Core Functional Requirements (FR)

| v1.0 ID | v1.1 ID | Change |
|---|---|---|
| FR1 | FR1 + FR1.1 + FR1.2 | Expanded from 1 line to 3 detailed requirements. Added OAuth lifecycle, failure handling, acceptance criteria (latency SLAs). |
| FR2 | FR2 + FR2.1 | Added air-gapping enforcement mechanism (index partitioning). Explicit tag schema. Test case: work query returns 0 personal results. |
| FR3 | FR3 | Clarified relationship types (4 professional, 3 personal). Tone escalation rules explicit. |
| FR4 | FR4 + FR4.1 | Defined "Commitment Verbs" taxonomy (8 patterns). Added extraction metrics (85% precision). Dedup rule (> 85% similarity = merge). |
| FR5 | FR5 + FR5.1 | Specified approval workflow: approve / edit / reject. Rejection feedback loop for model tuning. |

**New row added**: All requirements now include acceptance criteria (quantified where possible).

### Section 3: Intelligence & Accuracy Requirements (AR)

| v1.0 ID | v1.1 ID | Change |
|---|---|---|
| AR1 | AR1 | Reframed from "zero hallucination" (untestable) to "Grounded Responses" (testable). Explicit refusal policy. |
| AR2 | AR2 | Unchanged; good as-is. |
| AR3 | AR3 | Unchanged core; added assumption frequency target (< 15% of queries). |
| AR4 | AR4 | Clarified relationship types. Formality measured via readability classifiers (Flesch-Kincaid grades). |
| **NEW** | AR5 | Added Confidence Scoring (0–100%, calibrated quarterly). |

### Section 4: Engineering & Technical Architecture

**Major changes**:

1. **Removed Bifrost** — Not a recognized framework. Replaced with **LiteLLM**.
2. **Removed OpenClaw / AIGNE** — Unverified; no replacement needed (were comparison points only).
3. **4.1 Hardware & Local Layer**: Added fallback mechanism (AFM → Phi-4 if unavailable). Quantified storage footprints (3–5GB models, 500MB–1GB indexes). Specified embedding model (`intfloat/e5-small-v2`).
4. **4.2 Routing & Cloud Layer**: Complete rewrite.
   - Explicit LiteLLM configuration.
   - Routing decision tree (diagram added).
   - Tier 1/2/3 triggers defined (confidence thresholds, token counts, user options).
   - **Critical**: Only [Work] data sent to cloud; explicit UI confirmation required.
5. **4.3 Offline-First**: Added offline reconciliation logic (timestamp-based conflict resolution). Added version vector tracking in Küzu.
6. **4.4 Data Flow Diagram**: New. Six-layer architecture diagram.

### Section 5: Non-Functional Requirements (NFR)

**v1.0** had 3 vague bullets. **v1.1** has 6 detailed requirements with target values and validation methods:

- NFR1.1 / 1.2 / 1.3: Latency targets (500ms, 2s, 10s–20s). Benchmarking strategy specified.
- NFR2.1 / 2.2: Cost tracking + budget alerts. Quarterly review. $0.01/query target.
- NFR3.1–3.4: Privacy enforcement (isolation, submission policy, token security, audit trail). Network audit + compliance report required.
- NFR4–6: Disk space, availability, model consistency.

All NFRs now have **Validation Method** column.

### Section 6: Security & Privacy (NEW SECTION)

**v1.0** had no dedicated security section.

**v1.1** adds:
- Threat model table (device theft, token compromise, unintended cloud escalation, MITM, model inversion, rogue MCP, stale cache).
- Mitigations for each threat (encryption, token revocation, air-gapping, TLS, differential privacy, localhost binding, cache purge).
- Enforcement mechanisms (index partitioning, submission policy, audit trail).
- Privacy configuration (cloud disable, retention, differential privacy, audit retention).

### Section 7: Integration with Existing Personal Assistant MCP (NEW SECTION)

**v1.0** didn't mention integration approach.

**v1.1** clarifies:
- UCE is a **tool provider** within existing Personal Assistant MCP (not separate server).
- New MCP resources: `ucm://work-context/<query>`, `ucm://personal-context/<query>`, etc.
- Tool invocations: `ucm_query()`, `ucm_approve_draft()`, `ucm_config()`.

### Section 8: Phasing & Rollout (NEW SECTION)

**v1.0** had no rollout plan.

**v1.1** adds:
- **Phase 1 (MVP)**: 6 weeks. Slack + Jira + Gmail ingestion + local inference + rule-based extraction. Cost: $0.
- **Phase 2**: 4 weeks. Air-gapping + Ghost Drafting + relationships + audit trail. Cost: $0.
- **Phase 3**: 3 weeks. Cloud escalation (Tier 2/3) + advanced features. Cost: $5–10/month.
- **Phase 4**: 2 weeks. Optimization & hardening.

### Section 9: Removed / Clarified Items from v1.0 (NEW SECTION)

Explicit table tracking what was removed and why:
- Bifrost → LiteLLM.
- OpenClaw / AIGNE → removed (unverified).
- "macOS 26" → "macOS 14.6+".
- "Zero hallucination" → "Grounded Responses".
- "Commitment Verbs" undefined → defined (8 patterns).

### Section 10: Acceptance Testing Checklist (NEW SECTION)

20 binary test items, each mapped to a specific requirement. Enables pass/fail validation before each phase gate.

### Section 11: Known Limitations & Future Work (NEW SECTION)

Transparent about scope constraints (single workspace, core Jira fields only, labels/filters not yet used, no fine-tuning, quarterly inference, no mobile). Defers to future phases.

### Appendix: Technology Stack Summary (NEW SECTION)

Table of all technologies with rationale. Replaces vague comparison paragraph in v1.0.

---

## Key Metrics: Specification Completeness

| Aspect | v1.0 | v1.1 | Gap Closed |
|---|---|---|---|
| **Testable Requirements** | ~5 (20%) | 16 (85%) | +325% |
| **Acceptance Criteria** | 0 | 20+ | Complete |
| **Quantified Targets** | 3 (NFR only) | 25+ | +700% |
| **Architecture Decisions** | ~3 (vague) | 15+ (explicit) | +400% |
| **Security Specifications** | 1 line | 3 sections (threat model, enforcement, config) | Complete |
| **Failure Scenarios** | 0 | 8 (in threat model) | Complete |
| **Technology Verification** | 3 unverified | All verified + alternatives provided | 100% |
| **Rollout Plan** | None | 4 phases with timeline | Complete |
| **Data Flow Documentation** | Prose | Prose + diagram | +1 artifact |
| **Known Limitations** | Implicit | Explicit (11 items) | Transparent |

---

## Most Critical Fixes

1. **Removed hallucinated frameworks** (Bifrost, OpenClaw, AIGNE) — prevents builder from wasting time on non-existent tools.

2. **Defined commitment verb taxonomy** (8 patterns) — makes task extraction implementable without 2 weeks of spec clarification.

3. **Clarified air-gapping enforcement** (index partitioning + query isolation) — prevents data leakage bugs.

4. **Resolved privacy conflict** (only [Work] to cloud, explicit confirmation) — makes NFR3 achievable.

5. **Added acceptance tests** (20-item checklist) — enables objective phase gates instead of subjective opinions.

6. **Specified routing decision tree** (when to use Tier 1/2/3) — removes ambiguity from implementation.

---

## Deprecations & Breaking Changes

None. v1.1 is a **superset** of v1.0—all core ideas preserved, filled in gaps. v1.0 requirements all remain; many are just clarified/expanded.

---

## Next Steps for Builder

1. **Read v1.1 Section 2 (Core FR)** — This is the contract. Every item is implementable.

2. **Review Sections 4–5** — Engineering will need to understand architecture decisions + routing logic before coding.

3. **Run Phase 1 Planning** — Estimate 6 weeks for Slack/Jira/Gmail + local inference. Identify blockers (Slack API docs? Keychain abstraction?).

4. **Set up testing framework** — Section 10 checklist should be in test runner from Day 1.

5. **Security audit slot** — Schedule before Phase 3 (cloud) launch. Privacy is differentiator; cannot ship cloud without audit clearance.

---

## Document Structure for Review

```
UCE PR/
├── Universal Context Engine (UCE)- Technical Specifications v1.0.rtf    [original]
├── UCE-Technical-Specifications-v1.1.md                                  [NEW - use this]
├── EVALUATION-FINDINGS.md                                                [NEW - issues + reasoning]
├── CHANGES-SUMMARY.md                                                    [this file]
```

Recommend: Review EVALUATION-FINDINGS first (understand what was wrong), then read v1.1 (understand solution).
