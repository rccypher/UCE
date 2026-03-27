# Personal Assistant → UCE Gap Analysis

**Source spec:** UCE Technical Specifications v1.1
**Project reviewed:** `/Users/jemunos/Projects/Personal-Assistant`
**Date:** 2026-03-26
**[Needs Verification]** — Analysis based on source file reads; not yet validated against running system.

---

## Executive Summary

The existing Personal Assistant project has substantial infrastructure that maps to UCE requirements, but has five critical gaps that block UCE compliance: (1) no Jira connector, (2) air-gapping uses a binary sensitive/not-sensitive model rather than Work/Personal/Shared partitioning, (3) no commitment verb extraction or task creation pipeline, (4) no Ghost Drafting / Review Queue workflow, and (5) storage layer is GRDB/SQLite with a custom vector index — not LanceDB + Küzu as specified. The routing architecture is solid and mostly reusable; the privacy enforcement model requires a significant rearchitecting of how tags propagate through the pipeline.

---

## Section 1: FR1 — Unified Data Ingestion

### FR1 (Slack, Jira, Gmail via MCP)

| Source | Status | Notes |
|---|---|---|
| **Slack** | Present | `SlackConnector`, `SlackAPIClient`, `SlackOAuthManager` in `ChatIntegration`. RTM event-driven. Feeds `ChatIngestionPipeline`. |
| **Jira** | **Absent** | No `Jira` target in `Package.swift`. No connector, no OAuth manager, no polling loop. Zero files. |
| **Gmail** | Present | `GmailSyncManager`, `GmailOAuthManager` in `Email` target. Delta-sync via historyId. 15-min polling. |
| **Outlook** | Present (bonus) | `OutlookSyncManager`, `OutlookOAuthManager` — not in UCE spec but present. Delta query via Graph API. |

**Gap severity:** Jira = **Absent** (blocks FR1 acceptance).

**Required work:**
- Add `Jira` target to `Package.swift`
- Implement `JiraOAuthManager` (OAuth2 PKCE — same pattern as Bedrock/Gmail/Outlook)
- Implement `JiraConnector` with JQL polling (`updated >= <last sync timestamp>`, 60s interval)
- Implement `JiraWebhookReceiver` for webhook delivery path (Phase 1 spec says polling is acceptable)
- Wire into `ChatIngestionPipeline` alongside Slack

### FR1.1 (OAuth Token Lifecycle)

| Component | Status | Notes |
|---|---|---|
| Keychain storage | Present | All OAuth managers use Keychain via `PKCEOAuthSession` (Bedrock target). Pattern is consistent across Gmail, Outlook, Slack. |
| Token refresh before expiry | Present | `getValidAccessToken()` pattern present in all managers — refreshes if expired. Not confirmed at 5min pre-expiry margin specifically. |
| Revocation clears caches | Partial | `disconnect()` revokes token + clears Keychain. Does not confirm that downstream ingested data is purged from LanceDB/vector index within 10s. |

**Gap severity:** Minor — token lifecycle mechanics exist; cache purge on revocation needs explicit wiring.

### FR1.2 (Failure Handling & Backpressure)

| Component | Status | Notes |
|---|---|---|
| Retry on transient failure | Partial | `NetworkMonitoring` target exists with offline queue manager. Exponential backoff not confirmed at specified intervals (1s, 2s, 4s, 8s, 16s). |
| Auth failure UI notification | Partial | Error propagation exists but UI notification path not confirmed in Overlay. |
| Continued local operation on failure | Present | NetworkMonitoring/offline queue pattern supports this. |

**Gap severity:** Minor — backpressure mechanics exist; exact retry intervals and UI notification path need verification.

---

## Section 2: FR2 — Contextual Air-Gapping

### FR2 Core (Work/Personal/Shared tagging)

**Current model:** `SensitivityClassifier` in `Memory` module uses a binary sensitive/not-sensitive classification.
- Two-pass: metadata first (source-based flags for iMessage, Gmail, file paths), then content-based PII regex
- Output: `SensitivityProfile` with boolean `isSensitive` + exception list
- Used in `AssistantOrchestrator` as a privacy gate: sensitive queries stay on Tier 1 (local)

**UCE requirement:** Three-partition model — `[Work]`, `[Personal]`, `[Shared]` — applied at ingestion time. Source-based deterministic rules (e.g., Slack workspace → `[Work]`, personal Gmail → `[Personal]`). Override available in UI.

**Gap severity:** **Significant refactor** — not just adding values to an enum. The current model classifies queries; UCE requires classifying ingested data at write time and enforcing at read time via separate indexes.

**Required work:**
1. Define `ContextTag` enum: `.work`, `.personal`, `.shared`
2. Add tag-assignment rules at `ChatIngestionPipeline` ingestion: Slack → `.work`, personal Gmail → `.personal`, Outlook calendar → infer by attendee domain, etc.
3. Store tag on every ingested item (message, email, Jira issue) in the storage layer
4. Propagate tag through to vector index at write time (FR2.1 below)
5. Pass tag filter on every retrieval call — query engine must refuse cross-partition returns
6. Add UI override: user can re-tag any item

### FR2.1 (Index-level partitioning with LanceDB)

**Current model:** `VectorIndexManager` in `Memory` — custom in-house vector index backed by GRDB/SQLite. Single unified index with no partitioning.

**UCE requirement:** Separate LanceDB indexes for `[Work]` and `[Personal]`. `[Shared]` indexed in both. Query scope enforced at index selection.

**Gap severity:** **Storage layer replacement** — VectorIndexManager needs to be replaced or wrapped to support LanceDB-backed dual indexes. This is the largest single architectural change required.

**Required work:**
1. Integrate LanceDB (likely via a Swift FFI shim or local HTTP API from a Python/Rust LanceDB subprocess)
2. Create two separate LanceDB tables: `work_embeddings` and `personal_embeddings`
3. `[Shared]` items write to both tables
4. Replace `VectorIndexManager` search path with tag-scoped LanceDB query
5. Audit log: every query records tag scope (to `audit.db` SQLite table — existing GRDB infrastructure can serve this)

**Note on Küzu:** UCE v1.1 specifies Küzu for the relational graph. The existing `RelationshipStore` in `Core` uses GRDB/SQLite. Küzu migration is lower priority than LanceDB (Küzu handles relationship graph; existing GRDB schema is functional). Defer Küzu to Phase 2 unless performance testing shows GRDB is inadequate for graph traversal.

---

## Section 3: FR3 — Hierarchical Relationship Awareness

**Current model:** `RelationshipTypeRegistry` (actor) in `Core` — category-based org with Professional, Social, Project, Temporal, Topic categories. Has bidirectional mapping (manages ↔ managed_by). Strength/confidence multipliers. Icon metadata.

**UCE requirement:** Boss, Peer, Direct Report, Skip-Level (professional) + Family, Friend, Acquaintance (personal). Response formality varies by type (Boss/Skip-Level = formal + high priority; Peer = neutral; Direct Report = supportive + mentoring).

**Gap severity:** **Partial** — the taxonomy structure is close. The category system supports the required relationship types; the `manages`/`managed_by` bidirectional pair maps to Boss/Direct Report. Skip-Level is absent.

**Required work:**
1. Add `skipLevel` and `skipLevelOf` to `RelationshipTypeRegistry` Professional category
2. Wire relationship type into `AssistantOrchestrator` system prompt construction — currently the system prompt does not inject relationship context from the graph
3. Add formality escalation logic: when relationship == `.manages` (boss) or `.skipLevel`, add formality instruction to prompt
4. `StyleLearner` in `ChatIntegration` already tracks tone — evaluate whether it can be fed relationship-type signals to tune formality output
5. Inference from Slack/email patterns: `ChatIngestionPipeline` extracts entities via `CoreMLNLPEngine` but does not assign relationship edges from communication frequency — this needs a lightweight relationship inference pass (quarterly, per spec)

---

## Section 4: FR4 — Proactive Task Extraction

**Current model:** `IntentDetector` + `AdvancedIntentDetector` in `ChatIntegration` — general intent classification (question, task, casual, scheduling, etc.). Multi-dimensional (intent type, formality, urgency, topic, confidence). Does not create To-Do items or extract commitment signals.

**UCE requirement:** 8-pattern commitment verb taxonomy (promise, request, deadline, blocker, decision, escalation, followup, approval gate). Extraction on every new message. Draft To-Do items with source attribution. Fuzzy dedup (> 85% semantic similarity within 24h = merge).

**Gap severity:** **Absent** — intent detection exists but outputs routing signals, not task objects. No task store, no dedup logic, no To-Do schema.

**Required work:**
1. Define `CommitmentSignal` type: verb category, source message ID, source attribution (Slack thread URL / Jira ticket ID / email UID), extracted text, extracted deadline (if any), assigned person, confidence score
2. Define `DraftTask` type: `CommitmentSignal` + relationship context + draft action + approval state
3. Implement `CommitmentExtractor` as a new module or extension of `AdvancedIntentDetector`:
   - Rule-based pass for high-confidence patterns (regex on 8-pattern taxonomy from FR4.1)
   - Local AFM/Phi-4 pass for ambiguous cases
   - Output: `[CommitmentSignal]`
4. Wire `CommitmentExtractor` into `ChatIngestionPipeline` — after entity extraction, before memory storage
5. Implement task dedup: vector similarity on commitment text within 24h window (can use LanceDB once it's in place; short-term, use `VectorIndexManager`)
6. Store `DraftTask` in a new `TaskStore` (SQLite via GRDB is fine — tasks are structured, not semantic)
7. Expose tasks via MCP as `ucm://task-extract/<message-id>`

---

## Section 5: FR5 — Ghost Drafting

**Current model:** `ResponseValidator` + `ResponseQualityValidator` validate quality of AI-generated responses before surfacing. `StyleLearner` tracks user tone preferences. No draft generation → approval workflow.

**UCE requirement:** For every extracted task, generate a Proposed Action (draft Slack reply, Jira comment, Gmail draft). Surface in Review Queue UI. User approves/edits/rejects. Rejected drafts log feedback reason.

**Gap severity:** **Absent** — validation infrastructure exists but is for checking existing responses, not for a staged approval workflow.

**Required work:**
1. Implement `GhostDraftGenerator`:
   - Input: `DraftTask` + source context (thread history from vector index) + relationship type
   - Routing: Tier 1 (local AFM/Phi-4) for initial draft; Tier 2 on low confidence
   - Output: `ProposedAction` with draft text, target system, confidence score, relationship metadata
2. Implement `ReviewQueue` (actor): stores `[ProposedAction]` by ID; supports approve/edit/reject operations
3. Implement `DraftPoster`: on approval, posts to source system via Slack API / Jira REST / Gmail API
4. Wire into `Overlay` UI: add Review Queue panel (list of pending drafts, approve/edit/reject buttons)
5. Implement feedback log: rejected drafts stored with reason taxonomy (6+ reasons per FR5.1)
6. Add MCP resources: `ucm://review-queue`, `ucm_approve_draft(task_id, action)`

---

## Section 6: AR1–AR5 — Intelligence & Accuracy Requirements

| Req | Status | Gap |
|---|---|---|
| **AR1 Grounded Responses** | Partial | `ClaimStore` + `ClaimRetriever` ground responses in stored claims. Source IDs not explicitly tagged on every output claim. Refusal on insufficient data not implemented. |
| **AR2 Source Attribution** | Partial | Memory extraction pipeline stores source metadata. Output formatting does not consistently include clickable Slack/Jira/Gmail deep links. |
| **AR3 Assumption Tagging** | Absent | No `<ASSUMPTION confidence='X'>` wrapper or user-flagging mechanism. |
| **AR4 Relationship-Aware Tone** | Partial | `StyleLearner` tracks tone; relationship graph exists. Not connected: relationship type does not currently influence system prompt formality instruction. |
| **AR5 Confidence Scoring** | Partial | `ComplexityEvaluator` produces routing scores. Per-output confidence scores not attached to task extractions or drafts. |

---

## Section 7: Architecture — Storage Layer

| UCE Spec | Current Project | Gap |
|---|---|---|
| LanceDB (vector) | `VectorIndexManager` (GRDB/SQLite custom) | Replace/wrap with LanceDB — largest infra change |
| Küzu (graph) | `RelationshipStore` (GRDB/SQLite) | Defer — GRDB graph queries functional; migrate in Phase 2 |
| SQLite (metadata, audit) | GRDB throughout | Present — GRDB is SQLite under the hood; create `audit.db` table |

---

## Section 8: Architecture — Routing Layer

| UCE Spec | Current Project | Gap |
|---|---|---|
| Tier 1: AFM SystemLanguageModel | Not implemented (macOS 14.6+ API) | Absent — `ComplexityEvaluator` uses heuristics, not AFM |
| Tier 1 fallback: Phi-4 mini (MLX) | Not implemented | Absent — no local SLM integration |
| Tier 2: Bedrock Nova Lite / Haiku | Present — `Bedrock` target, AWS SSO PKCE | Present |
| Tier 3: OpenRouter | Absent | Absent — Anthropic direct only |
| LiteLLM subprocess | Absent | Absent — project uses native Swift HTTP client |
| Cost tracking per query | Absent | Absent — `ModelRouter` routes but does not log cost |
| Budget alerts | Absent | Absent |

**Note on LiteLLM:** UCE v1.1 specifies LiteLLM as a Python subprocess managing model fallback and cost tracking. This is a significant departure from the project's native Swift architecture. Options: (a) implement LiteLLM subprocess with Swift ↔ Python IPC, (b) reimplement cost tracking and multi-model routing natively in Swift (already partially present in `ModelRouter`). Option (b) avoids a Python dependency and aligns with the project's Swift-native design. This is an engineering decision — the spec states LiteLLM as the implementation but the outcome (multi-model routing, cost tracking) is what matters.

**AFM availability:** The project targets macOS 14+. `SystemLanguageModel` is macOS 14.6+. This is within range. AFM integration is the highest-value Tier 1 addition — replaces the current heuristic `ComplexityEvaluator` with on-device model classification.

---

## Section 9: Architecture — MCP Integration

**Current model:** `PersonalAssistantMCP` executable target — headless, runs as subprocess. Exposes `ClaimStore` + `KnowledgeModelV2` via MCP protocol. Used by Claude Code.

**UCE requirement:** UCE registers as a tool/resource provider within the existing MCP. Exposes 5 resources + 3 tool invocations (`ucm_query`, `ucm_approve_draft`, `ucm_config`).

**Gap severity:** **Additive** — MCP infrastructure exists. New UCE resources need to be added to `PersonalAssistantMCP`. No architectural conflict.

**Required work:** Add UCE resource handlers to `PersonalAssistantMCP`:
- `ucm://work-context/<query>`
- `ucm://personal-context/<query>`
- `ucm://task-extract/<message-id>`
- `ucm://review-queue`
- `ucm://audit/monthly-report`

---

## Section 10: NFR Gaps

| NFR | Status | Gap |
|---|---|---|
| NFR1.1 Local classification < 500ms | Unknown — no AFM yet | Blocks until AFM integrated |
| NFR1.2 Synthesis < 2s, TTFT < 200ms | Partial — streaming exists in Bedrock provider | Local MLX inference not implemented |
| NFR2.1 Cost tracking + budget alerts | Absent | `ModelRouter` routes but no cost log |
| NFR3.1 Personal data isolation (zero cloud) | Partial — SensitivityClassifier blocks sensitive content | Air-gap partition enforcement not complete |
| NFR3.4 Audit trail | Absent | No `audit.db` table, no query logging |
| NFR4 Disk space management | Absent | No storage quota or auto-cleanup |
| NFR5 Offline operation | Present — NetworkMonitoring offline queue | Stale-state flagging `[CACHED: Last sync Xh ago]` not implemented in UI |

---

## Prioritized Refactoring Plan

### Phase 1 blockers (UCE MVP)

1. **Jira connector** — new target, OAuth2 PKCE, JQL polling, wire to ingestion pipeline
2. **ContextTag model** — `[Work]`/`[Personal]`/`[Shared]` enum, tagging rules at ingestion, propagation through storage
3. **LanceDB integration** — replace/wrap `VectorIndexManager` with dual-index LanceDB; this unblocks FR2.1 and FR4 dedup
4. **CommitmentExtractor** — rule-based 8-pattern taxonomy, wire to `ChatIngestionPipeline`, `DraftTask` schema, `TaskStore`
5. **AFM integration** — `SystemLanguageModel` for intent classification (Tier 1); replaces heuristic `ComplexityEvaluator`

### Phase 2 (air-gapping + Ghost Drafting)

6. **FR2.1 enforcement** — query engine partition isolation, audit log (`audit.db`), UI tag override
7. **GhostDraftGenerator** — `ProposedAction` schema, draft generation via Tier 1/2, confidence scoring
8. **ReviewQueue** — actor + Overlay UI panel, approve/edit/reject, `DraftPoster` to source systems
9. **Relationship → formality** — wire `RelationshipTypeRegistry` type into system prompt construction, add Skip-Level node
10. **AR3 Assumption tagging** — wrapper in output formatter, user-flagging mechanism

### Phase 3 (cloud escalation + hardening)

11. **Cost tracking** — per-query cost log in `ModelRouter`, budget alerts, monthly report
12. **OpenRouter Tier 3** — add `OpenRouterProvider` alongside existing `BedrockProvider`
13. **NFR3.4 Audit trail** — full query audit log, monthly compliance report export
14. **Küzu migration** — replace `RelationshipStore` GRDB queries with Küzu embedded graph (if GRDB graph perf becomes limiting)

---

## What Exists and Can Be Reused As-Is

- `SlackConnector` + `SlackOAuthManager` — production-ready, wire to new tagging layer
- `GmailSyncManager` + `GmailOAuthManager` — production-ready
- `OutlookSyncManager` — bonus capability, not in UCE spec
- `Bedrock` provider (Tier 2) — present and working
- `PersonalAssistantMCP` server — add UCE resources, no rearchitecting
- `RelationshipTypeRegistry` — extend, do not replace
- `SensitivityClassifier` — repurpose as tag-assignment logic source for Personal detection; do not delete
- `ResponseValidator` / `StyleLearner` — reuse in Ghost Draft quality gate
- `CoreMLNLPEngine` NER — already extracts entities; extend to feed relationship inference
- `ClaimStore` / `ClaimRetriever` — ground AR1/AR2 output attribution (extend with source link formatting)
- GRDB infrastructure — keep for metadata/audit SQLite; LanceDB replaces vector index only
