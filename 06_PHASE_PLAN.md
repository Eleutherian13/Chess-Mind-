# 06 — Phase Plan and Dependency Map

## 1. Phase strategy

The project is divided by technical dependency and verification boundary. The sequence has 12 engineering phases after baseline approval. A later phase may be researched in parallel, but implementation must respect blocking dependencies.

## 2. Phase summary

| Phase | Name | Release | Exit condition |
|---|---|---|---|
| PH-00 | Discovery and baseline | Foundation | PRD, UX, architecture, contracts and scope approved |
| PH-01 | Repository and platform foundation | Release 1 | App, API, DB, auth and CI run consistently |
| PH-02 | Chess domain and game ingestion | Release 1 | PGN/FEN validated; board navigates legal game history |
| PH-03 | Stockfish runtime and jobs | Release 1 | Reproducible async engine analysis works |
| PH-04 | Candidate analysis and critical moments | Release 1 | Played move/candidates compared with traceable search metadata |
| PH-05 | Feature extraction and evidence graph | Release 1 | Typed evidence can be generated, stored and retrieved |
| PH-06 | Explanation generation and claim validation | Release 1 | Claims trace to evidence and unsupported claims are rejected/downgraded |
| PH-07 | Analysis Workspace and Counterfactual Lab | Release 1 | End-to-end core experience works in UI |
| PH-08 | Thought Replay and Socratic text coach | Release 2 | Reported intent is tested against evidence through controlled text tools |
| PH-09 | Personal Chess DNA and learning engine | Release 2 | Patterns, concepts, review and transfer exercises work with confidence controls |
| PH-10 | Realtime voice coach | Release 2 | User-consented position-aware voice works with safe tool execution and text fallback |
| PH-11 | Historical intelligence and platform imports | Release 3 | Selected sources imported/retrieved with terms and provenance |
| PH-12 | Production hardening, deployment and final audit | All | Public release gates and traceability are verified |

## 3. Detailed phase plans

### PH-00 — Discovery and baseline

**Purpose:** Convert the supplied ChessMind vision and execution constitution into one approved source of truth.

**Features:** PRD, personas, journeys, release scope, UX, architecture, schemas, API contracts, evidence definitions, risks, tests, phase plan and prompt library.

**Excluded:** Coding and deployment.

**Prerequisites:** Product vision and uploaded execution method are available.

**Deliverables:** This pack.

**Acceptance:** All agreed product capabilities map to requirements; risks and assumptions are explicit; no key dependency is unowned; baseline is approved.

**Completion:** Product owner confirms v1.0 or submits change requests.

### PH-01 — Repository and platform foundation

**Purpose:** Establish a reproducible development environment.

**Tasks:** Inspect repository; select package manager and versions; configure monorepo or documented repo layout; initialise Next.js; initialise FastAPI; configure environment validation; connect PostgreSQL; add Alembic; add JWT verification; add shared API types; configure lint, formatting, type checks, CI and `.env.example`.

**Excluded:** Full analysis features.

**Dependencies:** PH-00.

**Expected modules:** `apps/web`, `services/api`, `services/engine-worker`, `packages/contracts`, `database/migrations`, `docs` (adapt to existing repo after inspection).

**Acceptance:** Local development instructions work from clean clone; API health endpoint works; frontend can call API; database migration succeeds; auth protects sample private endpoint; CI passes.

### PH-02 — Chess domain and ingestion

**Purpose:** Establish correct canonical game and position state.

**Tasks:** PGN input validation; PGN parsing; preserve source; game metadata; move sequence; FEN generation; position context; legal move validation; repetition/history context; FEN import; board rendering; move list and navigation; sample game.

**Excluded:** Engine search and explanations.

**Dependencies:** PH-01.

**Acceptance:** Standard PGN, annotated PGN, empty/malformed PGN, illegal move, castling, en passant, promotion and repetition-context fixtures pass. Every selected ply resolves to the expected board and side to move.

### PH-03 — Stockfish runtime and asynchronous jobs

**Purpose:** Create safe, bounded and reproducible engine analysis.

**Tasks:** Pin Stockfish binary; UCI lifecycle; worker health; job table/claiming; profiles; cancellation; retries; timeout; raw UCI parser; score normalization; engine provenance; result persistence; job status API/events.

**Excluded:** LLM explanation.

**Dependencies:** PH-02.

**Acceptance:** Worker starts, analyses known positions, validates PVs, stores metadata, handles timeout/crash/cancel/restart and never exposes UCI publicly.

### PH-04 — Candidate analysis and critical moments

**Purpose:** Compare the played move with candidates in a fair and understandable way.

**Tasks:** MultiPV first search; fixed-root candidate searches; played-move analysis; comparable budget policy; eval swing; mate detection; critical moment scoring; selectable candidate lines; branch-ready analysis artifacts.

**Excluded:** Stable player diagnosis.

**Dependencies:** PH-03.

**Acceptance:** Candidate comparison records side perspective and search settings; incomparable search budgets are labelled; critical-moment heuristics are documented and do not overclaim.

### PH-05 — Feature extraction and evidence graph

**Purpose:** Build structured board facts and traceability relationships.

**Tasks:** Material/state features; legal attack maps; check status; hanging-piece candidates; pawn-structure descriptors; line-difference features; typed evidence nodes/edges; source metadata; graph persistence and retrieval.

**Excluded:** Unsupported strategic detector claims; learned concept embeddings.

**Dependencies:** PH-04.

**Acceptance:** Deterministic features pass fixture tests; graph references are valid; each feature has a definition and provenance; no detector emits unsupported high-level strategic conclusions.

### PH-06 — Explanation generation and claim validation

**Purpose:** Generate readable chess explanations without sacrificing correctness.

**Tasks:** LLM adapter; prompt templates; strict JSON schema; evidence bundle; claim validation; abstention; level adaptation; explanation cache; benchmark harness; human review format.

**Excluded:** Voice and unconstrained autonomous agents.

**Dependencies:** PH-05.

**Acceptance:** Invalid evidence IDs rejected; illegal moves rejected; unsupported claims downgraded/omitted; factual claims traceable; the model cannot return a line that the server has not validated.

### PH-07 — Analysis Workspace and Counterfactual Lab

**Purpose:** Deliver Release 1 user experience.

**Tasks:** Workspace layout; board; eval display; move list; critical moments; explanation panel; evidence highlights; variation replay; branch model; branch comparison; text coach; saved notes; progressive UI states; No-Spoiler Mode; Opponent’s Best Objection; responsive/accessibility audit.

**Excluded:** Voice, historical database, advanced personal profile.

**Dependencies:** PH-02 through PH-06.

**Acceptance:** E2E import → analyse → explain → click evidence → replay → create alternative branch → compare → save note works; original game remains unchanged.

### PH-08 — Thought Replay and Socratic text coach

**Purpose:** Capture user-reported reasoning and challenge it using evidence.

**Tasks:** Thought record; candidate/goal/expected-reply extraction; editable intent summary; pre-reveal Move Confidence; Decision Quality vs Move Quality report from reported reasoning; comparison against engine response; Socratic levels; hint progression; coach tool allowlist; session context versioning.

**Excluded:** Claim that recollection equals actual internal thought; voice.

**Dependencies:** PH-07.

**Acceptance:** Every conversation turn is bound to a position and branch; stale context is handled; thoughts are clearly labelled as reported; user can edit/delete; Socratic mode does not reveal full answer before configured stage.

### PH-09 — Personal Chess DNA and learning engine

**Purpose:** Convert repeated observations into calibrated learning recommendations.

**Tasks:** Error taxonomy; observation context; minimum sample policies; confidence labels; user profile snapshots; concept state; fresh exercise selection; attempt evaluation; scheduling; transfer metrics.

**Excluded:** Personality labels or numerical 0–100 skill scores without calibration.

**Dependencies:** PH-08 and benchmark data from PH-06.

**Acceptance:** A single game cannot create a definitive trait diagnosis; each pattern can be inspected; review item is fresh and relevant; mastery changes are reproducible; transfer is measured separately from move accuracy.

### PH-10 — Realtime voice coach

**Purpose:** Add natural speech without moving chess authority into the voice model.

**Tasks:** Realtime session endpoint; ephemeral credentials/server-mediated WebRTC; mic consent; activity indicator; transcript; interruption; tool routing; board sync; audio/text fallback; retention preferences; cost/latency telemetry.

**Excluded:** Autonomous arbitrary tool execution.

**Dependencies:** PH-08; Realtime provider account/config.

**Acceptance:** Browser never receives standard API key; coach interruption works; chess tool calls are server-authorised and validated; voice can fall back to text; raw audio retention follows user preference.

### PH-11 — Historical intelligence and platform imports

**Purpose:** Add human practice and external game import without conflating them with engine truth.

**Tasks:** Data-source registry; Lichess adapter; Chess.com PubAPI adapter; serial rate control; opening explorer; curated licensed master sample; position-structure filtering; historical result metadata; source attribution.

**Excluded:** Bulk multi-terabyte ingest and human-move “bestness” scores.

**Dependencies:** PH-07, source terms review.

**Acceptance:** Provider import is repeat-safe; source/terms are recorded; historical frequency shown with sample/filters/date; engine recommendation is a separate visual layer.

### PH-12 — Hardening, deployment and final audit

**Purpose:** Deliver a secure, operable public application.

**Tasks:** Security tests; tenant isolation; load/latency tests; accessibility; dependency/SBOM review; Stockfish licensing bundle; backups/restore; observability; quota/billing controls as needed; production deploy; smoke tests; full traceability audit; known limitations and README.

**Dependencies:** All release scope phases.

**Acceptance:** Public URL works; all Release 1 mandatory requirements verified; no critical/high unresolved defects; license and privacy review complete; deployed full journey passes.

## 4. Dependency graph

```mermaid
flowchart TD
  P0[PH-00 Baseline] --> P1[PH-01 Foundation]
  P1 --> P2[PH-02 Chess Domain]
  P2 --> P3[PH-03 Engine Runtime]
  P3 --> P4[PH-04 Candidate Analysis]
  P4 --> P5[PH-05 Evidence Graph]
  P5 --> P6[PH-06 Explanation and Validation]
  P6 --> P7[PH-07 Workspace and Branches]
  P7 --> P8[PH-08 Thought Replay / Socratic]
  P8 --> P9[PH-09 Learning Engine]
  P8 --> P10[PH-10 Voice]
  P7 --> P11[PH-11 History / Integrations]
  P7 --> P12[PH-12 Hardening / Release]
  P9 --> P12
  P10 --> P12
  P11 --> P12
```

PH-09, PH-10 and PH-11 can be separate workstreams after PH-08/PH-07 respectively, but PH-12 release audit includes every feature claimed in the release.

## 5. Ticketing convention

- Epic: `E01` … `E12` mapped to phases.
- Feature: `F-###` mapped to FR IDs.
- Task: `T-###` mapped to prompts.
- Defect: `BUG-###`.
- Change: `CR-###`.

Each ticket must include owner, dependency, acceptance criteria, test evidence and status. Statuses: `NOT GENERATED`, `READY`, `IN PROGRESS`, `BLOCKED`, `IMPLEMENTED`, `TESTED`, `VERIFIED`, `REQUIRES CORRECTION`.
