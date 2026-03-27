# UCE Technical Specifications v1.2 — Addendum

**Extends:** UCE Technical Specifications v1.1
**Date:** 2026-03-26
**Scope:** Three new requirement areas not addressed in v1.1:
1. Generic connector framework (FR6) — plug-in ingestion for any data source
2. PII-aware cloud LLM routing (extension to §4.2) — connect to any cloud LLM without exposing user-defined PII
3. On-demand UI generation (FR7) — generate and persist graphical interfaces on demand
4. Cloud search integration (FR8) — primary source identification for research/investigation

---

## FR6 — Generic Connector Framework

### FR6 Core: Connector Protocol

Every data source (email, chat, file system, calendar, IRC, RSS, REST API, etc.) must implement a single `Connector` protocol. The framework handles all cross-cutting concerns (auth, retry, dedup, tagging, scheduling). Connector authors implement only source-specific logic.

**Protocol definition (normative):**

```swift
protocol Connector: Actor {
    // Identity
    static var connectorID: String { get }       // stable reverse-DNS, e.g. "com.uce.slack"
    static var displayName: String { get }
    static var category: ConnectorCategory { get } // .chat | .email | .fileSystem | .calendar
                                                   // | .search | .irc | .social | .custom
    static var defaultContextTag: ContextTag { get } // .work | .personal | .shared

    // Auth
    var authState: AuthState { get async }         // .unauthenticated | .authenticated | .expired
    func authenticate() async throws              // opens browser/dialog as needed
    func deauthenticate() async                   // revokes + purges cached data

    // Lifecycle
    func connect() async throws                   // establish connection / register webhook
    func disconnect() async                       // clean teardown
    var connectionState: ConnectionState { get }   // .disconnected | .connecting | .live | .degraded

    // Fetch
    func fetchEvents(since cursor: Cursor?) async throws -> FetchResult
    // FetchResult = (events: [RawEvent], nextCursor: Cursor?, hasMore: Bool)

    // Real-time (optional — provide default no-op if not supported)
    func startStreaming(handler: @escaping (RawEvent) async -> Void) async throws
    func stopStreaming() async
}
```

**`RawEvent` (universal envelope):**

```swift
struct RawEvent: Sendable, Codable {
    let id: String                     // source-native unique ID
    let connectorID: String            // which connector produced this
    let timestamp: Date
    let author: String?                // display name or email
    let authorID: String?              // source-native user ID
    let body: String                   // plain-text normalized content
    let bodyHTML: String?              // original HTML if available
    let attachments: [Attachment]      // files, images, links
    let metadata: [String: String]     // source-specific key/value (thread ID, ticket key, etc.)
    let contextTag: ContextTag?        // override; nil = use connector default
    let sensitivity: SensitivityHint  // .unknown | .likelyPII | .likelySafe
}
```

**`Cursor` (pagination state):**

```swift
enum Cursor: Sendable, Codable {
    case timestamp(Date)
    case token(String)          // opaque continuation token (e.g., Gmail historyId, Jira JQL bookmark)
    case offset(Int)
    case composite([Cursor])    // for sources with multi-dimensional pagination
}
```

### FR6.1: Connector Registration & Discovery

- Connectors register themselves at app startup via `ConnectorRegistry.register(MyConnector.self)`
- Registry is the single source of truth for installed connectors; `ConnectorRegistry.available` returns all registered types
- Settings UI (auto-generated via FR7) lists all registered connectors with status indicators
- New connectors: drop a `.swift` file or `.connector` package into `Sources/Connectors/`. No changes to `Package.swift` required beyond adding a file to the existing `ChatIntegration` or a new `Connectors` target.

### FR6.2: Connector Host (framework-managed cross-cutting concerns)

`ConnectorHost` wraps every connector and provides — without any connector author involvement:

| Concern | Behavior |
|---|---|
| **Retry / backpressure** | Exponential backoff: 1s, 2s, 4s, 8s, 16s, then dead-letter. Circuit breaker opens after 5 consecutive failures. |
| **Deduplication** | SHA-256 of `(connectorID, event.id)` stored in `event_dedup` SQLite table. TTL: 24h window. |
| **Context tagging** | `event.contextTag ?? connector.defaultContextTag` written to every stored item. |
| **PII pre-screening** | `PIIScanner` runs on `body` before storage; flags any fields matching PII taxonomy (FR6.3). |
| **Scheduling** | Poll interval configured per connector (default 60s). Real-time streaming preferred; polling as fallback. |
| **Auth token lifecycle** | `ConnectorHost` calls `authenticate()` when `authState == .expired`. Token stored in Keychain under `com.uce.<connectorID>`. |
| **Rate limit detection** | HTTP 429 / API-specific rate limit signals pause the connector and schedule resume at `Retry-After`. |
| **Cursor persistence** | Last successful cursor stored in SQLite (`connector_cursors` table) and restored on restart. |

### FR6.3: Connector Categories and Reference Implementations

Each category defines a recommended sub-protocol with category-specific helpers:

| Category | Sub-Protocol | Required extras |
|---|---|---|
| `Chat` | `ChatConnector` | `threadID` field on `RawEvent.metadata`; `reply(to: eventID, body: String)` for Ghost Drafting post-back |
| `Email` | `EmailConnector` | `subject`, `from`, `to`, `ccList` on `RawEvent.metadata`; `sendReply(to: messageID, body: String, draft: Bool)` |
| `FileSystem` | `FileConnector` | `filePath`, `mimeType`, `version` on metadata; read-only by default; write requires explicit `canWrite: Bool` flag |
| `Calendar` | `CalendarConnector` | `startDate`, `endDate`, `attendees` on metadata |
| `IRC` | `IRCConnector` | `channel`, `nick`, `serverHost` on metadata |
| `Search` | `SearchConnector` | Defined in FR8 |
| `Custom` | `Connector` base | No extras required |

**Reference implementations shipped with UCE:**

- `SlackConnector` (Chat) — already implemented; refactor to `ChatConnector` sub-protocol
- `GmailConnector` (Email) — already implemented; refactor
- `OutlookConnector` (Email) — already implemented; refactor
- `JiraConnector` (Custom) — to be built per gap analysis
- `RSSConnector` (Custom) — lightweight; useful for news/research feed ingestion

### FR6.4: Acceptance Criteria

- A new connector implemented against the `Connector` protocol ingests data correctly with zero changes to `ConnectorHost`, `ChatIngestionPipeline`, `CommitmentExtractor`, or `VectorIndexManager`.
- Connector author writes exactly one file (the connector implementation). Auth, retry, dedup, tagging, and scheduling are fully handled by the host.
- Integration test: add `TestConnector` (generates synthetic `RawEvent`s), confirm events appear in LanceDB index within 10s, confirm dedup suppresses exact duplicates, confirm retry fires on simulated 429.

---

## §4.2 Extension — PII-Aware Cloud LLM Routing

### Cloud Provider Agnosticism

The UCE inference router must support any cloud-hosted LLM without being hard-coded to specific providers. The routing layer is extended to:

1. Accept any OpenAI-compatible endpoint (virtually all major providers: Anthropic, OpenAI, Google, Mistral, Cohere, Together AI, Groq, Perplexity, Fireworks, etc.)
2. Accept any AWS Bedrock model ARN
3. Accept any locally-reachable OpenAI-compatible server (Ollama, LMStudio, llama.cpp server)

**Provider configuration schema (stored in `uce_config.db`):**

```json
{
  "providers": [
    {
      "id": "anthropic-haiku",
      "displayName": "Claude 3.5 Haiku (Anthropic)",
      "tier": 2,
      "endpointType": "openai-compatible",
      "baseURL": "https://api.anthropic.com/v1",
      "modelID": "claude-3-5-haiku-20241022",
      "keychainKey": "com.uce.provider.anthropic",
      "maxTokens": 4096,
      "costPerMToken": 0.80,
      "allowedContextTags": ["work"],
      "piiPolicy": "redact"
    },
    {
      "id": "local-phi4",
      "displayName": "Phi-4 mini (local)",
      "tier": 1,
      "endpointType": "openai-compatible",
      "baseURL": "http://localhost:11434/v1",
      "modelID": "phi4-mini",
      "keychainKey": null,
      "costPerMToken": 0.0,
      "allowedContextTags": ["work", "personal", "shared"],
      "piiPolicy": "passthrough"
    }
  ]
}
```

### PII Redaction Policy

User defines PII categories in settings. Before any text is sent to a cloud provider with `piiPolicy: "redact"`, the `PIIRedactor` transforms the payload:

**PII taxonomy (user-configurable, defaults shown):**

| Category | Default | Examples |
|---|---|---|
| `names` | on | Full names of people → `[PERSON_1]`, `[PERSON_2]` (consistent within session) |
| `emails` | on | Email addresses → `[EMAIL_1]` |
| `phones` | on | Phone numbers → `[PHONE_1]` |
| `addresses` | on | Street addresses → `[ADDRESS_1]` |
| `organizations` | off (user opt-in) | Company/org names → `[ORG_1]` |
| `financials` | on | Account numbers, card numbers → `[FINANCIAL_1]` |
| `locations` | off | City/country names → `[LOCATION_1]` |
| `custom` | user-defined | Regex patterns user adds manually |

**Redaction mechanics:**
- `PIIRedactor` runs on the full request payload (system prompt + user message + context) immediately before HTTP dispatch
- Replacements are consistent within a single request (same entity → same token every time it appears)
- Replacement map stored in memory for the duration of the request; used to de-anonymize the response before it is shown to the user
- De-anonymization: `[PERSON_1]` → original name restored in the output text before display
- Redaction map is never persisted to disk or logged

**Enforcement:**
- `piiPolicy: "redact"` is mandatory for all Tier 2/3 cloud providers unless user explicitly sets `piiPolicy: "passthrough"` with explicit acknowledgment in settings
- `[Personal]`-tagged context is never sent to cloud regardless of PII policy (enforced by air-gap layer, not by redaction)
- Redaction applies only to `[Work]` and `[Shared]` data sent to Tier 2/3

**Acceptance criteria:**
- Redaction test: send a payload containing a name, email, phone, and address to a mock endpoint; verify zero PII in the HTTP request body as captured by network interceptor
- De-anonymization test: mock endpoint returns response containing `[PERSON_1]`; verify output shown to user contains the original name
- Provider agnostic test: configure a local Ollama endpoint as a Tier 1 provider; verify requests route correctly and cost tracking logs $0.00

---

## FR7 — On-Demand UI Generation

### FR7 Core: UI Generation Engine

UCE can generate, render, and persist graphical interfaces on demand in response to natural language requests. UIs are generated once and stored for reuse; subsequent requests for the same UI type load the persisted version.

**Trigger examples:**
- "I need a settings panel for Jira connector" → generates and opens a settings form
- "Show me my spending vs savings this month as a chart" → generates and opens a data visualization
- "I need a dashboard for my review queue" → generates and opens an approval workflow UI

**System components:**

1. **`UIGenerationRouter`** — classifies UI requests, selects appropriate generator
2. **`SettingsUIGenerator`** — form-based UIs for connector/system configuration
3. **`VisualizationGenerator`** — charts, graphs, and tables from data queries
4. **`DashboardGenerator`** — composite UIs combining multiple data sources
5. **`UIStore`** — persists generated UIs as SwiftUI View definitions; keyed by `(intentType, dataSourceID)`
6. **`UIRenderer`** — renders persisted SwiftUI definitions in the Overlay window

### FR7.1: Settings UI Generation

On request for a settings interface for any registered connector or system component:

1. `UIGenerationRouter` identifies the target (e.g., `JiraConnector`)
2. System introspects the connector's `settingsSchema` (see below) — a declarative definition of configurable fields
3. `SettingsUIGenerator` converts schema → SwiftUI `Form` view
4. Generated view is stored in `UIStore` keyed by `"settings.<connectorID>"`
5. On subsequent "open Jira settings" request, loads from `UIStore` (no re-generation)
6. Changes saved to `uce_config.db`; connector notified via `connectorDidUpdateSettings()`

**`ConnectorSettingsSchema` (added to `Connector` protocol):**

```swift
struct SettingsField {
    let id: String
    let displayName: String
    let type: FieldType         // .text | .toggle | .picker(options) | .secureText | .number | .duration
    let defaultValue: Any?
    let validationRule: String? // regex or "required"
    let helpText: String?
}

protocol Connector {
    // ... existing protocol ...
    static var settingsSchema: [SettingsField] { get }
}
```

### FR7.2: Data Visualization

On request for a chart or graph:

1. `UIGenerationRouter` parses the data query (e.g., "bank statements, spending vs savings, this month")
2. System identifies available data sources via `ConnectorRegistry` — checks for a `FileConnector` with bank statement files, or a `CustomConnector` for financial data
3. Runs data query through `AssistantOrchestrator` to extract structured data (amounts, dates, categories)
4. `VisualizationGenerator` selects chart type:
   - Time series (amounts over time) → line chart
   - Category comparison (spending vs savings) → bar or stacked area chart
   - Distribution (spending by category) → pie/donut chart
   - Tabular data → sortable table
5. Renders via Swift Charts (native, no external dependency)
6. Generated visualization stored in `UIStore` keyed by `"viz.<queryHash>"` with the query used to populate it
7. Subsequent opens refresh data but preserve layout; user can pin a visualization to the Overlay as a persistent widget

**Data context tagging:** Visualization queries respect air-gap partitioning. Financial data tagged `[Personal]` will not be combined with `[Work]` data in the same chart without explicit user permission.

### FR7.3: UI Persistence and Management

- All generated UIs stored in `ui_store.db` (SQLite) as serialized SwiftUI `ViewDefinition` objects
- User can list, rename, delete, and re-open stored UIs via "Manage UIs" panel (itself a generated settings UI)
- UI definitions are versioned: schema changes regenerate the UI; data changes only refresh data
- Maximum stored UIs: 100 (oldest evicted first; user-configurable)

**Acceptance criteria:**
- "I need a settings UI for Slack" → opens a form within 3s; closing and reopening loads from store, not re-generated
- "Show me my spending this month" → data visualization renders within 5s given available data; chart type matches data shape
- `UIStore` persists across app restarts; 10 stored UIs load correctly after cold start

---

## FR8 — Cloud Search Integration

### FR8 Core: Search Connector Protocol

Cloud search services (web search, academic databases, news aggregators, etc.) implement the `SearchConnector` sub-protocol. Results are treated as read-only, temporally bounded, and unverified — clearly distinguished from indexed personal data.

```swift
protocol SearchConnector: Connector {
    // Returns ranked results
    func search(query: String, options: SearchOptions) async throws -> [SearchResult]
}

struct SearchOptions: Sendable {
    let maxResults: Int          // default 10
    let dateRange: DateRange?    // nil = no constraint
    let sourceType: SourceType?  // nil = all; .academic | .news | .web | .patent
    let language: String?        // ISO 639-1; nil = any
    let safeSearch: Bool         // default true
}

struct SearchResult: Sendable {
    let id: String
    let title: String
    let url: URL
    let snippet: String
    let sourceType: SourceType
    let publishedDate: Date?
    let author: String?
    let domain: String
    let credibilityScore: Float? // FR8.1
    let citationCount: Int?      // for academic sources
}
```

### FR8.1: Source Credibility Scoring

For research and investigation queries, the system ranks sources by inferred credibility to distinguish primary sources from secondary or low-quality references.

**Credibility signals:**

| Signal | Weight | Source |
|---|---|---|
| Domain authority | 0.25 | Alexa rank / Majestic TF-CF (cached, updated monthly) |
| Academic citation count | 0.30 | Crossref DOI lookup (for .academic results) |
| Publication type | 0.20 | Peer-reviewed journal > preprint > news > blog > social |
| Author credential match | 0.15 | Author domain affiliation check (e.g., `.edu`, `.gov`, `.org`) |
| Recency penalty | 0.10 | Documents > 3 years old penalized 0.05/year for fast-moving topics |

**Output:** `credibilityScore` in `SearchResult` (0.0–1.0). Displayed in UI as a colored indicator (green > 0.7, yellow 0.4–0.7, red < 0.4).

**Primary source identification:** Results with `credibilityScore > 0.7` AND `sourceType == .academic` or domain in `trusted_domains` registry (user-editable) are flagged as `[PRIMARY SOURCE]` in the output. User can add or remove domains from the registry.

### FR8.2: Reference Implementations

| Provider | Type | Authentication |
|---|---|---|
| Brave Search API | Web | API key (Keychain) |
| Bing Web Search (Azure) | Web | API key (Keychain) |
| Semantic Scholar | Academic | No auth required |
| OpenAlex | Academic | No auth required |
| PubMed E-utilities | Academic | No auth required (rate limited) |
| NewsAPI | News | API key (Keychain) |

All implemented as `SearchConnector`s registered via `ConnectorRegistry`. Provider selection is user preference in settings.

### FR8.3: Research Query Workflow

When the user issues a research or investigation query (intent classifier detects `SearchIntent`):

1. `AssistantOrchestrator` routes to `ResearchWorkflow`
2. `ResearchWorkflow` decomposes query into 1–3 sub-queries
3. Runs sub-queries against all configured `SearchConnector`s in parallel
4. Deduplicates by URL + title similarity
5. Ranks by `credibilityScore` descending
6. Feeds top N results into the inference tier for synthesis (same air-gap + PII rules apply)
7. Output includes:
   - Synthesized answer with inline citations (source ID → `SearchResult`)
   - Source list with credibility scores and `[PRIMARY SOURCE]` flags
   - `<ASSUMPTION>` tags where synthesis required inference beyond search results

**Search results are never stored in the personal knowledge index** — they are ephemeral, session-scoped, and evicted when the session ends. User can explicitly save a result to the index ("remember this article") which stores it as a `[Shared]`-tagged item with `[Unverified — source: web]` annotation.

### FR8.4: Privacy in Search

- Search queries inherit the context tag of the conversation they occur in
- `[Personal]`-context search queries are routed only to local or privacy-preserving providers (Brave Search — no query logging; Kagi — user account required)
- `[Work]`-context search queries may use any configured provider
- Search query text is subject to PII redaction (same policy as cloud LLM routing in §4.2 extension) before dispatch

**Acceptance criteria:**
- Research query ("what are the best primary sources on XYZ topic") returns results ranked by credibility within 5s
- Academic results from Semantic Scholar or OpenAlex flagged as `[PRIMARY SOURCE]` when `credibilityScore > 0.7`
- `[Personal]`-context search routes only to privacy-preserving providers; verified by audit log
- Custom provider added by user (any OpenSearch-compatible endpoint) works correctly via `SearchConnector` implementation

---

## Revised Technology Stack (v1.2 additions)

| Component | Technology | Rationale |
|---|---|---|
| **Connector Framework** | Native Swift protocol + `ConnectorHost` actor | Zero external dependency; type-safe; extensible without framework changes |
| **PII Redaction** | `PIIRedactor` (local, synchronous) | Must run in-process before HTTP dispatch; no external service |
| **Cloud LLM routing** | LiteLLM (Python subprocess) OR native `ModelRouter` extension | LiteLLM preferred for multi-provider config management; native Swift acceptable if Python dependency is undesirable |
| **UI Generation** | Swift Charts (visualization) + SwiftUI Form (settings) | Native macOS, no external dependency, renders in Overlay |
| **UI Persistence** | SQLite via GRDB (`ui_store.db`) | Consistent with existing persistence layer |
| **Web Search** | Brave Search API (primary), Semantic Scholar / OpenAlex (academic) | Brave: no query logging, API key required; Semantic Scholar: free, no auth |
| **Domain Authority Cache** | Local SQLite table, updated monthly | Avoid live Alexa/Majestic calls per search; batch refresh acceptable |

---

## Revised Phasing

v1.1 phasing unchanged for Phases 1–4. New requirements layer on as:

**Phase 1 (MVP) additions:**
- Refactor `SlackConnector`, `GmailConnector`, `OutlookConnector` to `Connector` protocol
- Build `ConnectorHost` with retry, dedup, auth lifecycle
- Add `JiraConnector` (already required per gap analysis)

**Phase 2 additions:**
- `PIIRedactor` + `ProviderConfig` schema (required before any cloud escalation testing)
- `SettingsUIGenerator` (generates connector settings panels; needed for provider configuration UI)
- `BraveSearchConnector` (web search baseline)

**Phase 3 additions:**
- `VisualizationGenerator` + `UIStore`
- Academic search connectors (Semantic Scholar, OpenAlex)
- Credibility scoring + `[PRIMARY SOURCE]` flagging
- Full `ResearchWorkflow`

**Phase 4 additions:**
- `DashboardGenerator` for composite UIs
- Additional search providers (NewsAPI, PubMed)
- Custom PII category support in UI

---

## Open Items

1. **PII de-anonymization fidelity** — consistent entity replacement within a request is straightforward; cross-request consistency (same person referenced in follow-up query) requires a session-scoped entity map. Decide: session-scoped (cleared on app restart) or persistent (encrypted in Keychain).

2. **UIStore format** — SwiftUI views cannot be serialized directly. Options: (a) store the generation prompt + schema diff that produced the view and re-run generation on load (fast for simple forms, slower for complex dashboards); (b) serialize the view as a codable `ViewDefinition` DSL. Option (b) is more robust but requires defining the DSL. Engineering decision.

3. **Financial data ingestion** — "bank statements synthesized as a chart" assumes a financial data connector exists. Bank statement ingestion options: (a) user uploads CSV/OFX/QFX file via FileConnector; (b) Plaid API integration (OAuth, sensitive financial data). File-based is simpler and avoids Plaid PII concerns; recommend starting with FileConnector.

4. **Search result staleness** — results are session-ephemeral per spec. If user wants to track a topic over time (e.g., "monitor news about X"), a `SearchSubscription` mechanism is needed (periodic re-run + delta notification). Deferred to Phase 4.
