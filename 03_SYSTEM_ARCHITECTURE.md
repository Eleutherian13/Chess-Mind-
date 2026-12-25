# 03 — System Architecture

## 1. Architecture goals

- Reproducible chess analysis.
- Strong separation between chess facts and language generation.
- Traceable evidence for every important claim.
- Position and branch awareness across the UI and coach.
- Durable background analysis.
- Practical deployment for a small public product.
- Low operational complexity.

## 2. System topology

```mermaid
flowchart LR
  Browser[Next.js Web Client] -->|HTTPS / JWT| API[FastAPI Modular Monolith]
  API --> DB[(PostgreSQL)]
  API --> JOBS[Analysis Job Table]
  WORKER[Stockfish Worker] --> JOBS
  WORKER --> ENGINE[Stockfish UCI Process]
  WORKER --> DB
  API --> LLM[LLM Provider Adapter]
  API --> STORAGE[Object Storage]
  API --> PROVIDERS[External Chess API Adapters]
  API --> VOICE[Realtime Voice Session Adapter - later]
```

## 3. Runtime components

### Web client

Responsibilities:
- Render pages and the chessboard.
- Maintain transient board UI state and active branch.
- Upload/paste PGN and FEN.
- Submit analysis jobs and display status.
- Render explanations and evidence references.
- Send position-scoped coach messages.

Must not:
- Decide that an engine line is correct.
- Persist authoritative game state.
- trust its own user ID/owner IDs.
- call the LLM provider directly with secret credentials.

### API application

FastAPI modules:

1. `identity`: JWT verification and current-user context.
2. `games`: import, parsing workflow and source metadata.
3. `chess_domain`: canonical game/position/branch operations.
4. `analysis`: request, job lifecycle and result retrieval.
5. `engine`: UCI process adapter and search config definitions.
6. `features`: deterministic tactical/structural features.
7. `evidence`: evidence graph and claim validation.
8. `explanations`: provider-neutral generation and validation.
9. `coach`: conversation context and tool allowlist.
10. `learning`: notes initially; profile and scheduler later.
11. `integrations`: Lichess/Chess.com adapters later.
12. `privacy`: export/delete/retention controls.

### Engine worker

- Claims jobs with row locking / `SKIP LOCKED`.
- Starts and monitors a pinned Stockfish binary.
- Enforces node/time budget, process isolation and cancellation.
- Normalises score perspective and mate scores.
- Validates returned PV moves with backend chess rules.
- Stores raw and normalised results with provenance.
- Releases/restarts workers after engine errors or timeout.

One engine process per worker is the initial model. Do not share one UCI process across concurrent jobs without explicit multiplexing and tests.

### PostgreSQL

System of record for users' games, positions, jobs, analyses, branches, evidence, explanations, conversations and learning records. Store large audio or exported reports in object storage.

### LLM adapter

- Receives a bounded evidence bundle and user question.
- Uses strict structured output.
- Cannot invent or execute arbitrary chess moves.
- Cannot access the database directly.
- Can request only allowlisted backend tools.
- Returns claim/evidence references and uncertainty.
- Is independently validated before display.

## 4. Position and branch identity

A FEN string is necessary but not always sufficient to represent all draw/repetition context. Store:

- Canonical FEN.
- Game ID and ply where applicable.
- Parent position ID.
- Move history/context hash.
- Side to move.
- Rights and clocks embedded by FEN.
- Repetition context reference/hash for analysis cache correctness.

Do not key the analysis cache on piece placement alone. Cache identity must include canonical position state, relevant repetition context, engine binary/network identity and all search settings.

Branches are immutable trees:

- A branch has a parent branch and fork position.
- Moves are appended as branch nodes.
- Reanalysis creates a new analysis run, not an overwrite of source data.
- Returning to the source game does not mutate branch state.

## 5. Analysis lifecycle

```mermaid
stateDiagram-v2
  [*] --> QUEUED
  QUEUED --> RUNNING
  QUEUED --> CANCELLED
  RUNNING --> PARTIAL
  PARTIAL --> RUNNING
  RUNNING --> SUCCEEDED
  RUNNING --> FAILED
  RUNNING --> CANCEL_REQUESTED
  CANCEL_REQUESTED --> CANCELLED
  FAILED --> QUEUED: retry permitted
  SUCCEEDED --> [*]
  CANCELLED --> [*]
```

A job is idempotent for an owner + request idempotency key. It records enqueue/start/end timestamps, progress stage, retries, cancellation and error code. Partial outputs are clearly marked provisional.

## 6. Engine strategy

### Search presets

Use named, bounded configuration profiles, not fixed depth promises:

- **Quick:** small node/time budget, low MultiPV; navigation and initial candidate.
- **Standard:** balanced budget, multiple candidates, normal game review.
- **Deep:** selected positions/branches only, larger bounded budget.

Store actual nodes/depth/time. The depth reached varies by position and hardware. Never imply that a preset guarantees a universal depth or correctness.

### Candidate comparison

1. Initial MultiPV search identifies candidates.
2. Analyse played move and top candidate with comparable fixed-root searches.
3. Analyse one or two alternatives selected by user or heuristic.
4. Search strongest defensive responses.
5. Compare only equivalent or sufficiently similar budgets; otherwise display “search budgets differ”.

MultiPV splits compute across lines. Do not treat a shallow MultiPV ordering as a final ranking without candidate verification.

### Score model

Store score perspective explicitly. Normalise to White's perspective for persistent comparison. Use typed centipawn or mate score, plus bound indicator (`EXACT`, `LOWERBOUND`, `UPPERBOUND`). Do not treat mate scores as centipawn values. Store WDL only if the engine/configuration supports it and the provenance is retained.

## 7. Evidence-first explanation flow

```mermaid
flowchart TD
  POS[Validated Position] --> ENG[Engine Search]
  ENG --> CAND[Candidate and PV Records]
  CAND --> FEAT[Deterministic Feature Extraction]
  FEAT --> GRAPH[Evidence Graph]
  CAND --> GRAPH
  GRAPH --> CLAIMS[Claim Candidates]
  CLAIMS --> LLM[Structured Explanation Generation]
  LLM --> VALID[Independent Claim Validator]
  VALID -->|Supported| UI[Explanation and Proof UI]
  VALID -->|Insufficient| ABSTAIN[Downgrade / Ask for More Search / Abstain]
  ABSTAIN --> UI
```

No LLM output becomes a verified claim solely because it passes JSON schema validation.

## 8. Module interfaces

| Module | Public operation | Input | Output |
|---|---|---|---|
| Game ingestion | `import_pgn()` | PGN bytes/text, owner, source | canonical game, parse warnings |
| Position manager | `get_position_context()` | game/branch + ply | FEN, legal moves, repetition context |
| Engine orchestrator | `submit_analysis()` | position context, profile | job ID |
| Engine worker | `analyse()` | canonical position, search config | raw UCI info + normalised lines |
| Candidate analyzer | `compare_candidates()` | root position, candidate moves | comparable line records |
| Feature extractor | `extract_features()` | position + candidate + line | typed feature records |
| Evidence graph | `build_graph()` | analysis, features, claims | evidence nodes/edges |
| Claim validator | `validate_claim()` | typed claim + evidence IDs | supported/unsupported/uncertain result |
| Explanation service | `generate()` | validated evidence bundle, level | structured explanation draft |
| Coach orchestrator | `respond()` | session context, user message | answer + tool activity + evidence IDs |
| Learning engine | `record_attempt()` | user, concept, attempt evidence | mastery update and next review |

Use Pydantic interfaces at module boundaries. Keep engine-specific types out of frontend contracts.

## 9. Error and resilience design

- Use stable error codes, safe user messages and detailed server logs.
- Never return raw engine stderr, SQL errors, tokens or provider secrets.
- Retry transient provider errors with bounded exponential backoff and jitter.
- Do not retry invalid input, ownership failures or deterministic validation failures.
- Use request idempotency keys for imports/jobs where applicable.
- Job cancellation is best effort; record a clear terminal state.
- Worker startup health check includes engine readiness and version/hash.
- On database outage, do not report a job as complete until results are committed.

## 10. Deferred architecture

Do not add Redis, vector database, graph database, separate microservices, distributed tracing vendor, event streaming platform or Kubernetes in Release 1 without measured need. PostgreSQL tables with typed evidence edges are sufficient for the first evidence graph. Use a vector index only after you have a labelled retrieval benchmark showing that structured filtering is insufficient.
