# Universal Context Engine (UCE): Technical Specifications v1.1

## 1. PROJECT OVERVIEW

The Universal Context Engine (UCE) is a local-first, privacy-centric personal assistant for the MacBook Pro. It integrates real-time data from Slack, Jira, and Gmail—distinguishing between Work and Personal contexts via mandatory metadata tagging—and automates task extraction and draft proposal through a "Ghost Drafting" workflow. All inferences default to local execution; cloud escalation is restricted to work-tagged context only.

---

## 2. CORE FUNCTIONAL REQUIREMENTS (FR)

| ID | Requirement | Description | Acceptance Criteria |
|---|---|---|---|
| **FR1** | Unified Data Ingestion | Real-time and delta-polling integration for Slack, Jira, and Gmail via MCP protocol. Ingestion includes metadata tagging (source, timestamp, author) and deduplication. | Slack: < 5s latency from event to local index (RTM or Events API). Jira: webhook or < 60s polling interval. Gmail: < 120s polling interval. Zero duplicates within 24h window. |
| **FR1.1** | OAuth Token Lifecycle | Secure storage and rotation of Slack/Jira/Gmail API tokens in macOS Keychain. Token refresh triggered 5min before expiry. Revocation/logout clears all local caches for that source. | All tokens encrypted at rest in Keychain (default encryption). Rotation log maintained. Logout clears ingested data from token owner within 10 seconds. |
| **FR1.2** | Failure Handling & Backpressure | Transient ingestion failures (network, API rate limit, auth expiry) do not block local operation. Queued events retry exponentially (1s, 2s, 4s, 8s, 16s, then stop). Critical failures (auth revocation, account deletion) flag in UI and halt ingestion for that source. | System continues serving cached data on ingestion failure. Failed queue drained automatically post-recovery. User notified of auth failures. |
| **FR2** | Contextual Air-Gapping | Mandatory metadata tagging of all ingested data as `[Work]`, `[Personal]`, or `[Shared]`. Search and synthesis queries are filtered by tag at query time; no personal data is included in work-context responses. | Tagging applied at ingestion time via deterministic rules (source-based + inferred from calendar/contacts). Tag override available in UI. Query filtering validated via test suite: work-context query with personal data in source returns zero results. |
| **FR2.1** | Air-Gapping Enforcement Mechanism | Index-time partitioning: maintain separate LanceDB indexes for `[Work]` and `[Personal]`. `[Shared]` items indexed in both. Search queries specify target tag(s); results cannot cross partition boundaries. | Query engine enforces partition isolation. Audit log records every query and its tag scope. Monthly compliance report generated. |
| **FR3** | Hierarchical Relationship Awareness | A relational graph (Küzu) maps professional (Boss, Peer, Direct Report, Skip-Level) and personal (Family, Friend, Acquaintance) relationships. Extracted tasks and drafted responses reference relationship context to determine priority and formality escalation. | Relationship graph updated via manual curation (UI) and inferred from Slack/email communication patterns (quarterly refresh). Response formality varies by relationship type: Boss/Skip-Level → formal + high priority; Peer → neutral; Direct Report → supportive + mentoring tone. |
| **FR4** | Proactive Task Extraction | Automated identification of commitment signals ("I'll X", "Can you Y", "Let's schedule Z") in Slack, Jira, and email to create draft To-Do items with source attribution and relationship context. Extraction triggered on all new messages; deduplication via fuzzy matching (> 85% semantic similarity within 24h = merged task). | Commitment signal taxonomy defined (8 core patterns: promise, request, decision, deadline, followup, question, approval gate, blocker). Extraction precision ≥ 85% on validation set. Duplicate merge accuracy ≥ 90%. |
| **FR4.1** | Task Extraction Taxonomy | Commitment Verbs: promise ("I'll", "we'll commit"), request ("can you", "would you"), deadline ("by Friday", "EOD"), blocker ("waiting on", "blocked by"), decision ("decided to", "going with"), escalation ("needs approval from"), followup ("check in on", "circle back"). Non-signals: rhetorical questions, exclamations, editorial comments (excluded via NLP classifier). | Taxonomy validated against 500+ manually labeled Slack messages. False positive rate < 5%. False negative rate < 10%. |
| **FR5** | Ghost Drafting | For every extracted task, system generates a "Proposed Action"—either a draft reply (Slack), ticket comment (Jira), or email draft (Gmail)—using relationship context and prior conversation. User must explicitly approve, modify, or reject each draft before it posts. Rejected drafts feed into a feedback log for model tuning. | Draft quality validated by user (approve/modify/reject). Approval rate tracked (target > 70%). Modified drafts compared to original for learning. All drafts timestamped with relationship and confidence metadata. |
| **FR5.1** | Draft Approval Workflow | Drafts surfaced in a dedicated "Review Queue" UI. User can: (a) Approve as-is, (b) Edit + approve, (c) Reject. Approved drafts post to source system immediately; edits bypass model and preserve user intent. Rejected drafts stored with feedback reason (too formal, too informal, inaccurate, off-topic, etc.). | Review queue updates in real-time. Post latency < 2s. Feedback taxonomy supports 6+ rejection reasons. Monthly feedback aggregation informs model retraining. |

---

## 3. INTELLIGENCE & ACCURACY REQUIREMENTS (AR)

| ID | Requirement | Implementation | Acceptance Criteria |
|---|---|---|---|
| **AR1** | Grounded Responses | All factual claims in system outputs must be traceable to retrieved source data. Model reasoning is allowed for synthesis (connecting ideas across sources) but not for generation of novel information. If source data is insufficient, system refuses the query and returns "[DATA INSUFFICIENT]". | Every output claim tagged with source ID (Slack message ID, Jira ticket ID, email UID). Quarterly audit: 100 random claims spot-checked for source attribution. All claims traceable. Refusal rate on insufficient-data queries: 100%. |
| **AR2** | Source Attribution | Every claim includes a clickable link or footnote to the original source (Slack thread URL, Jira ticket deep link, Gmail message ID). Links function offline via local index ID; online links resolve to native apps (Slack, Jira, Gmail). | All outputs include source links. Link click-through tracked. 95%+ link validity (alive and correct on first click). |
| **AR3** | Assumption Tagging | When source data is incomplete or ambiguous, the system wraps reasoning in `<ASSUMPTION>` tags with confidence score (0–100%). Example: "<ASSUMPTION confidence='62'>Meeting location is Room 4, inferred from prior history.</ASSUMPTION>". User can flag assumptions as wrong; flagged assumptions exclude that inference pattern from future similar queries. | Assumptions appear in < 15% of queries. Flagged-as-wrong rate < 5%. Assumption confidence correlates with user approval (post-hoc validation: approved assumptions avg 78% confidence, rejected avg 35%). |
| **AR4** | Relationship-Aware Tone & Priority | Responses automatically escalate in formality and priority when addressing high-authority entities (Boss → formal + urgent; Peer → neutral; Direct Report → supportive). Relationship inferred from Küzu graph and validated against org chart (if available). Non-work relationships (friends, family) do not trigger priority escalation. | Formality measured via readability/tone classifiers (Flesch-Kincaid grade, sentiment, imperative ratio). Boss-targeted responses: avg grade 10–12. Peer: grade 8–10. Direct Report: grade 7–9. Tone classifier validates appropriateness (inter-rater agreement > 80%). |
| **AR5** | Confidence Scoring | Every extracted task, drafted response, and synthesis includes an explicit confidence score (0–100%). Scores train on user approval patterns (approved tasks avg 75%+ confidence; rejected avg < 50%). | Confidence scores calibrated quarterly against approval data. Calibration plot: confidence vs. actual approval rate must be near-diagonal (R² > 0.85). |

---

## 4. ENGINEERING & TECHNICAL ARCHITECTURE

### 4.1 Hardware & Local Inference Layer

**Primary Intent Classification**: Apple Foundation Models (AFM) via macOS 14.6+ `SystemLanguageModel` API for lightweight intent routing (classify message as work/personal, extract commitment signal type, route to model tier).

- **Availability**: AFM available in macOS 14.6 (Sonoma) and later. Stable API as of WWDC 2025.
- **Fallback**: If AFM unavailable, defer to Phi-4 mini (MLX).
- **Latency SLA**: < 500ms per classification request.

**Local SLMs**: Phi-4 mini or Llama 3.2 (3B-8B variant) optimized for Apple Neural Engine via MLX framework.

- Used for: task extraction synthesis, draft generation (Tier 1), offline fallback.
- Quantization: 4-bit or 8-bit (for speed/quality tradeoff on M3/M4 Pro).
- Storage: ~3–5GB on-disk per model (LMStudio or Ollama abstraction for model management).
- Latency SLA: < 2s per full generation (< 500 tokens).

**Local Vector & Relational Storage**:

- **LanceDB**: Vector embeddings for Slack/Jira/email. Indexes ingested text, metadata, timestamps.
  - Index size: ~500MB–1GB per 6 months of Slack/Jira (typical volume).
  - Retention: 2 years (user-configurable).
  - Embedding model: `intfloat/e5-small-v2` (local, 33MB) for speed; user can upgrade to larger embeddings (laggy but higher quality).

- **Küzu**: Relational graph for relationship/hierarchy data, task deduplication edges, and audit logs.
  - Schema: nodes (persons, messages, tasks, events) + edges (authored, mentions, relates-to, extracted-from, approved-by).
  - Storage: ~50–100MB for 2 years typical.

- **SQLite**: Metadata and operational data (ingestion logs, token cache, draft review history, feedback tags).
  - Storage: ~100MB for 2 years.

### 4.2 Routing & Cloud Escalation

**Inference Router**: LiteLLM (not Bifrost; Bifrost is not a recognized routing framework and has been removed). LiteLLM runs locally as a Python subprocess, managing model fallback, rate limits, and cost tracking.

- Supports: AFM (via OpenAI-compatible endpoint), local MLX models, AWS Bedrock, OpenRouter, Anthropic API.
- Configuration: user specifies tier budgets (max spend/month on Tier 2/3).

**Least-Cost Routing Logic**:

1. **Tier 1 (Free, Local)**: AFM + local Phi-4/Llama.
   - Task extraction, simple intent routing, offline fallback.
   - Triggers: all initial requests (default).

2. **Tier 2 (Cheap Cloud)**: AWS Bedrock Nova Lite or Claude 3.5 Haiku.
   - Cross-source synthesis, draft refinement, complex extraction edge cases.
   - Triggers: when Tier 1 confidence < 60% OR query token count > 2000 OR user explicitly requests "high quality".
   - Cost: ~$0.003–0.005 per request (Nova Lite cheaper).
   - Data sent: `[Work]` tag only; never `[Personal]` or `[Shared]`.

3. **Tier 3 (Frontier)**: Claude 3.7 or GPT-5 via OpenRouter.
   - Boss-level synthesis, strategic advice, multi-week planning.
   - Triggers: user explicitly requests OR system recommends after Tier 2 failure (rare).
   - Cost: ~$0.01–0.05 per request.
   - Data sent: `[Work]` tag only; explicit user confirmation before sending.

**Routing Decision Tree**:

```
Query arrives
  ├─ Classify: work/personal/shared (local AFM) < 500ms
  ├─ Extract tag metadata
  ├─ If [Personal] or [Shared] with personal elements
  │   └─ Route to Tier 1 (local only)
  ├─ If [Work] + confidence(local) > 75%
  │   └─ Serve from Tier 1
  ├─ If [Work] + confidence(local) 60–75%
  │   └─ Offer Tier 2 upgrade; default to Tier 1
  ├─ If [Work] + confidence(local) < 60% + user requests "best"
  │   └─ Escalate to Tier 2 with cost disclosure
  └─ If Tier 2 fails or user selects "best possible"
      └─ Escalate to Tier 3 with explicit approval + cost dialog
```

### 4.3 Offline-First & Delta-Sync Strategy

**Local Mirror**: Maintains configurable retention (default 7 days, user-adjustable 1–90 days) of Slack messages, Jira issues, Gmail headers + snippets (full body on-demand download).

- Slack: ~1MB per day for active user (2–5 channels, typical volume).
- Jira: ~500KB per day (subscribed boards/filters).
- Gmail: ~5–20MB per day (headers + snippet; full MIME download only on user request, cached for 7 days).

**Delta-Sync Mechanism**:

- Slack: Events API webhook (recommended) + nightly full sync for missed events. Incremental: last event timestamp.
- Jira: Webhook (if available) + polling (60s interval). Incremental: JQL query `updated >= <last sync timestamp>`.
- Gmail: Gmail API `/watch` endpoint + polling fallback (120s). Incremental: historyId tracking.

**Stale-State Flagging**: When query is served from cache (offline or degraded connectivity), response header includes `[CACHED: Last sync 2h ago; results may be stale]`. User can force refresh if online.

**Offline Reconciliation**: If user modifies a draft task offline and source message is edited/deleted online:
- Timestamp-based: task modification timestamp < message deletion = discard draft.
- Timestamp-based: task modification timestamp > message deletion = prompt user to re-verify.
- Version vector stored in Küzu to track divergence.

### 4.4 Data Flow Diagram

```
Sources (Slack, Jira, Gmail)
  ↓ (OAuth + MCP)
┌─────────────────────────────────┐
│  Ingestion Layer                │
│  - Token refresh (Keychain)     │
│  - Event dedup + tagging        │
│  - Retry backpressure           │
└─────────────────────────────────┘
  ↓
┌─────────────────────────────────┐
│  Storage Layer                  │
│  - LanceDB (vectors)            │
│  - Küzu (graph)                 │
│  - SQLite (metadata)            │
│  - 7-day local mirror           │
└─────────────────────────────────┘
  ↓
┌─────────────────────────────────┐
│  Air-Gapping Enforcement        │
│  - Tag-based partitioning       │
│  - Index isolation              │
│  - Query context injection      │
└─────────────────────────────────┘
  ↓
┌─────────────────────────────────┐
│  Inference Router (LiteLLM)     │
│  - Confidence scoring (local)   │
│  - Tier escalation logic        │
│  - Cost tracking                │
└─────────────────────────────────┘
  ↓
┌─────────────────────────────────┐
│  Execution Layer                │
│  Tier 1: AFM + Phi-4 (local)   │
│  Tier 2: Bedrock/Haiku (AWS)   │
│  Tier 3: Claude/GPT (OpenRouter)│
└─────────────────────────────────┘
  ↓
┌─────────────────────────────────┐
│  Output & Review                │
│  - Proposed action (draft)      │
│  - Review queue (user approval) │
│  - Post to source system        │
└─────────────────────────────────┘
```

---

## 5. NON-FUNCTIONAL REQUIREMENTS (NFR)

| ID | Requirement | Target | Validation Method |
|---|---|---|---|
| **NFR1.1** | Local Intent Classification Latency | < 500ms (p95) | Benchmark: 100 random queries, measure end-to-end. |
| **NFR1.2** | Local Synthesis Latency | < 2s (p95) for token generation; streaming + time-to-first-token < 200ms | Benchmark with MLX backend. |
| **NFR1.3** | Cloud Escalation Latency | < 10s (p95) for Tier 2 (Haiku); < 20s for Tier 3 (frontier model) | Network latency + model inference time. |
| **NFR2.1** | Cost Tracking & Budget | Tier 2/3 spend tracked per-day, per-month, per-query. User budget alerts at 75%, 90%, 100%. | Monthly cost report generated. Budget alerts trigger notification. |
| **NFR2.2** | Average Cost per Query | < $0.01 for typical work-context query (80% Tier 1, 15% Tier 2, 5% Tier 3 blend). | Cost attribution via LiteLLM logging. Quarterly review. |
| **NFR3.1** | Personal Data Isolation | 100% of `[Personal]` data remains on-device; 0 bytes sent to cloud. | Network packet inspection (tcpdump filter on source IP). Monthly audit. Breach = CRITICAL. |
| **NFR3.2** | Work Data Cloud Submission Policy | `[Work]` data submitted to Tier 2/3 only with explicit user UI confirmation per request. Data not retained by cloud provider beyond inference time (default; user can opt for longer retention for cost savings). | Audit log of every cloud submission with user consent timestamp. Cloud provider DPA reviewed annually. |
| **NFR3.3** | Token Security | All OAuth tokens stored in macOS Keychain (encrypted at rest). Token access audit-logged. Token revocation clears local caches within 10s. | Keychain audit log reviewed monthly. Revocation tested quarterly. |
| **NFR3.4** | Audit Trail | All queries, tag decisions, air-gap violations (attempted), and cloud escalations logged to local SQLite audit table with timestamp, user action, system decision, and source ID. Monthly compliance report generated. | Audit query latency < 100ms for 6-month window. Export to CSV/JSON for external review. |
| **NFR4** | Disk Space | Configurable retention; default 7 days. Typical footprint: 5–10GB for aggressive retention (90 days). | Space warning at 80% disk usage. Auto-cleanup of oldest data if space critical. |
| **NFR5** | Availability | System operates offline; cloud escalation degrades gracefully (Tier 1 fallback). No single-point-of-failure. | Test: network disconnect → system continues serving cached results within 500ms. Reconnect → auto-sync resumes. |
| **NFR6** | Model Consistency | Local model (Phi-4) vs. cloud model (Haiku) outputs on same input differ by < 15% (semantic similarity). | Quarterly A/B test: 100 queries across both paths, compare outputs. |

---

## 6. SECURITY & PRIVACY

### 6.1 Threat Model

| Threat | Impact | Mitigation |
|---|---|---|
| **Device theft or unauthorized access** | Attacker gains 7–90 days of cached personal/work data | Full-disk encryption (FileVault) required. Local cache encrypted with device-locked key (Secure Enclave). |
| **OAuth token compromise (Keychain extraction)** | Attacker can access Slack/Jira/Gmail on user's behalf | Tokens in Keychain with access control. Token revocation immediate. Audit log of all token access attempts. |
| **Unintended cloud escalation of personal data** | Personal data sent to AWS/OpenRouter | Air-gap enforcement: `[Personal]` never sent to cloud. Query-time tag validation. Network monitoring. |
| **Man-in-the-middle on cloud calls** | Attacker intercepts work data in transit | TLS 1.3 mandatory. Certificate pinning for critical endpoints (AWS Bedrock, OpenRouter). |
| **Model inversion attack** (attacker queries UCE to extract training data) | Attacker reconstructs private Slack/email context | Only source data served in outputs (no model internals exposed). Differential privacy (optional): add noise to embeddings before cloud submission (Tier 2/3 only). |
| **Rogue MCP server / network exposure** | Unauthorized access to local MCP interface | MCP server binds to localhost only (127.0.0.1:9000 default). Authentication token required for all MCP calls. |
| **Stale cached data post-logout** | Former user's data persists in cache after revocation | Token revocation triggers immediate cache purge for that user's Slack/Jira/Gmail. Purge verified within 10s. |

### 6.2 Enforcement Mechanisms

1. **Air-Gapping Enforcement**: Index-level partitioning (separate LanceDB indexes) + query-time tag injection. Query engine refuses to return results from `[Personal]` index if query context is `[Work]`. Violations logged.

2. **Cloud Submission Policy**: Every cloud escalation (Tier 2/3) requires explicit user UI confirmation. Request body includes: data size, model, cost estimate, retention policy. User must click "Send" within dialog. Confirmation logged.

3. **Audit Trail**: All queries, decisions, air-gap attempts, and cloud submissions logged to `audit.db` (SQLite) with:
   - Timestamp (UTC)
   - User action (query / approve / reject / escalate)
   - Query text (hashed if > 1KB)
   - Tag scope ([Work] / [Personal] / [Shared])
   - Model selected (Tier 1/2/3)
   - Result tags (what data was returned)
   - Outcome (success / refused / error)

4. **Monthly Compliance Report**: Automated export of audit log summary:
   - # queries by tag scope
   - # air-gap violations (attempted) = 0 (target)
   - # cloud escalations (with destination, model, cost)
   - # personal data sent to cloud = 0 (target)
   - Storage footprint by source
   - Token access audit summary

### 6.3 Privacy Configuration

User can configure:

- **Cloud escalation**: Disable entirely (Tier 1 only), or enable with per-request approval, or auto-escalate above confidence threshold.
- **Retention**: 1–90 days (default 7 days).
- **Differential privacy**: Add noise to embeddings before cloud submission (optional; degrades quality ~5%).
- **Audit log retention**: 1–24 months (default 6 months).

---

## 7. INTEGRATION WITH EXISTING PERSONAL ASSISTANT MCP

UCE does not run a separate MCP server. Instead, UCE registers as a **tool/resource provider** within the existing Personal Assistant MCP (already running on Jesse's MacBook).

**New MCP Resources exposed by UCE**:

- `ucm://work-context/<query>` — Execute query in [Work] context.
- `ucm://personal-context/<query>` — Execute query in [Personal] context.
- `ucm://task-extract/<message-id>` — Extract and propose action for a specific message.
- `ucm://review-queue` — Fetch pending draft approvals.
- `ucm://audit/monthly-report` — Fetch compliance report.

**Tool invocations**:

- `ucm_query(context, query)` → Route to appropriate inference tier, return grounded result.
- `ucm_approve_draft(task_id, action)` → Approve / modify / reject proposed action.
- `ucm_config(setting, value)` → Update user privacy/cost/retention preferences.

This allows Claude Code (running in the same Personal Assistant MCP session) to invoke UCE queries without network overhead.

---

## 8. PHASING & ROLLOUT

### Phase 1 (MVP): Core Ingestion + Local Inference

- Slack integration (Events API).
- Jira integration (polling 60s).
- Gmail integration (polling 120s).
- LanceDB + Küzu local storage.
- AFM + Phi-4 local inference.
- Basic task extraction (rule-based commitment verb matching).
- No Ghost Drafting (review only).

**Duration**: 6 weeks. **Cost**: $0 (local only).

### Phase 2: Air-Gapping + Ghost Drafting

- Implement [Work]/[Personal]/[Shared] tagging + enforcement.
- Build review queue UI + draft generation (Tier 1).
- Relationship graph (manual curation + inference).
- Confidence scoring calibration.
- Audit trail + compliance reporting.

**Duration**: 4 weeks. **Cost**: $0 (local only).

### Phase 3: Cloud Escalation + Advanced Features

- LiteLLM integration + Tier 2 routing (Bedrock/Haiku).
- Assumption tagging + explanation.
- Tier 3 routing (user-opt-in).
- Cost tracking dashboard.
- Differential privacy option.

**Duration**: 3 weeks. **Cost**: Pay-per-use (estimate $5–10/month at typical usage).

### Phase 4: Optimization & Hardening

- Model fine-tuning on user feedback.
- Performance optimization (latency targets).
- Security audit + penetration testing.
- Edge case handling (offline reconciliation, token expiry, etc.).

**Duration**: 2 weeks. **Cost**: $0 (internal labor).

---

## 9. REMOVED / CLARIFIED ITEMS FROM v1.0

| Item | Status | Reason |
|---|---|---|
| **Bifrost routing framework** | REMOVED | Not a recognized framework. Replaced with LiteLLM (de facto standard). |
| **OpenClaw / AIGNE frameworks** | REMOVED | Not recognized in public ML ecosystem. Likely hallucination. |
| **"macOS 26" AFM dependency** | CLARIFIED | Corrected to macOS 14.6+. AFM stable as of WWDC 2025. |
| **"Zero hallucination" (AR1)** | REFRAMED | Changed to "Grounded Responses" with explicit confidence scoring and refusal policy. |
| **"Commitment Verbs" (undefined)** | DEFINED | 8-core patterns with examples and NLP validation metrics. |
| **Cloud escalation policy (ambiguous)** | CLARIFIED | Only [Work] data sent to cloud, with explicit per-request UI confirmation. |

---

## 10. ACCEPTANCE TESTING CHECKLIST

- [ ] FR1: Ingestion latency < SLA for all three sources.
- [ ] FR1.1: OAuth tokens in Keychain; rotation works.
- [ ] FR1.2: Failed ingestion does not block queries; retry succeeds.
- [ ] FR2: All data tagged [Work]/[Personal]/[Shared] within 500ms of ingestion.
- [ ] FR2.1: Work-context query with personal source data returns zero results.
- [ ] FR3: Relationship graph populated; response tone varies by relationship type.
- [ ] FR4: Commitment extraction precision ≥ 85%; dedup accuracy ≥ 90%.
- [ ] FR5: Draft review queue functional; approved drafts post to source within 2s.
- [ ] AR1: 100% of claims traceable to source; refusal on insufficient data.
- [ ] AR2: All outputs include clickable attribution links; 95%+ validity.
- [ ] AR3: Assumptions appear < 15% of time; assumption confidence correlates with approval.
- [ ] AR4: Formality escalation measured; Boss-targeted responses formal (grade 10–12).
- [ ] AR5: Confidence scores calibrated (R² > 0.85).
- [ ] NFR1.1–1.3: Latency targets met under load (100 concurrent queries).
- [ ] NFR2.1–2.2: Cost tracking accurate; < $0.01/query on typical blend.
- [ ] NFR3.1: Zero personal data in cloud (packet inspection audit).
- [ ] NFR3.2: [Work] data submitted with explicit confirmation logged.
- [ ] NFR3.3: Token revocation clears cache within 10s; audit-logged.
- [ ] NFR3.4: Audit trail complete; monthly compliance report generated.
- [ ] NFR5: Offline operation verified; 500ms cache serving, auto-sync on reconnect.
- [ ] Security: Device theft scenario — encrypted cache unreadable without Keychain unlock.
- [ ] MCP Integration: New resources available in Personal Assistant MCP session.

---

## 11. KNOWN LIMITATIONS & FUTURE WORK

1. **Multi-workspace Slack**: Supports single primary workspace; multi-workspace support deferred to Phase 4.
2. **Custom Jira fields**: Ingests core fields only (issue key, summary, assignee, status, priority); custom field support opt-in in Phase 3.
3. **Gmail advanced features**: Labels and filters not yet used for tagging (will infer in Phase 2).
4. **Model fine-tuning**: Currently uses pre-trained models; on-device fine-tuning deferred to Phase 4 (requires LoRA or QLoRA).
5. **Relationship inference**: Quarterly re-inference only; real-time inference deferred to Phase 3 (too expensive).
6. **Mobile/multi-device**: UCE designed for single MacBook Pro; mobile/sync support out of scope for v1.x.

---

## Appendix: Technology Stack Summary

| Component | Technology | Rationale |
|---|---|---|
| **Local Intent Classification** | AFM (SystemLanguageModel) | Native, fast, privacy-first. Fallback: Phi-4 mini. |
| **Local Synthesis** | Phi-4 mini (MLX) | 3B model, Apple Neural Engine optimized, sufficient for drafts. |
| **Vector Search** | LanceDB | Embedded, local, production-ready. No external dependencies. |
| **Graph/Relational** | Küzu | Embedded graph DB, supports complex relationships, query efficient. |
| **Routing** | LiteLLM | De facto standard, multi-model support, cost tracking. |
| **Cloud Inference (Tier 2)** | AWS Bedrock (Nova Lite) | Cheapest option, on-device throughput sufficient. Alt: Claude 3.5 Haiku. |
| **Cloud Inference (Tier 3)** | OpenRouter (Claude 3.7 or GPT-5) | Multi-model access, user choice. |
| **Token Storage** | macOS Keychain | System-native encryption, device-locked. |
| **Audit Logging** | SQLite | Local, queryable, no external deps. |
| **MCP Integration** | Existing Personal Assistant MCP | Reuse existing infra; UCE is a tool provider, not separate server. |
