# 04 — Data Model and API Contracts

## 1. Data ownership rules

- Every private application record has `owner_id` or derives ownership through a parent record.
- The backend verifies ownership on every read, write, update and delete.
- Never accept `owner_id` as authoritative from request payloads.
- Imported provider IDs are metadata, not primary keys.
- Keep source PGN immutable after import; corrections create a new import revision or explicit metadata update.
- Use UUID primary keys and UTC timestamps.

## 2. Core relational model

See `database/schema.sql` for the initial DDL. Main entities:

| Entity | Purpose |
|---|---|
| `profiles` | App preferences and auth subject mapping |
| `games` | Canonical game metadata and source PGN |
| `game_moves` | Ordered SAN/UCI moves and resulting position IDs |
| `positions` | Canonical FEN and context hash |
| `analysis_jobs` | Durable async job lifecycle |
| `analysis_runs` | Immutable engine run and settings provenance |
| `engine_lines` | Candidate/PV and score data |
| `position_features` | Deterministic board and line features |
| `evidence_nodes` / `evidence_edges` | Typed reasoning graph |
| `explanations` / `explanation_claims` | Generated text and validated claims |
| `branches` / `branch_moves` | Immutable counterfactual trees |
| `coach_sessions` / `coach_turns` | Context-aware text/voice dialogue |
| `thought_records` | User-reported intent/recollection, confidence and expected reply (Release 2) |
| `learning_notes` | User-saved lessons linked to position and evidence |
| `move_confidence_records` | User confidence recorded before engine reveal (Release 2) |
| `learning_concepts` | Taxonomy and user concept state |
| `learning_observations` | Evidence that a concept occurred in a game |
| `learning_attempts` | Fresh-position retrieval and transfer performance |
| `review_schedule` | Next due date and scheduling state |
| `data_sources` | Provider, licence and import provenance |

## 3. Position identity and caching

A `position_id` identifies the stored position context in an application record. An `analysis_cache_key` must include:

- Canonical FEN (all six FEN fields).
- Repetition/history context hash where relevant.
- Variant/rule set (standard chess in initial scope).
- Engine binary/version and NNUE hash.
- Engine options (threads, hash, MultiPV, syzygy options if used).
- Search limits (nodes/time/depth) and analysis mode.

Never reuse analysis based only on the 64-square piece placement.

## 4. API conventions

- Base path: `/api/v1`.
- JSON request/response bodies except file upload endpoint.
- Bearer access token for authenticated routes.
- All timestamps RFC 3339 UTC.
- Pagination: `limit` + opaque `cursor` for lists.
- Analysis is asynchronous: submit → `202 Accepted` → poll or subscribe to events.
- Request IDs and idempotency keys are accepted for retriable writes.
- Stable error object: `{ "error": { "code", "message", "request_id", "details" } }`.

## 5. Main API endpoints

| Method | Path | Purpose |
|---|---|---|
| POST | `/api/v1/games/import` | Import PGN text/file |
| POST | `/api/v1/positions` | Create FEN analysis position |
| GET | `/api/v1/games` | List owner games |
| GET | `/api/v1/games/{game_id}` | Game metadata and moves |
| GET | `/api/v1/games/{game_id}/positions/{ply}` | Position context at ply |
| POST | `/api/v1/analysis/jobs` | Submit async analysis |
| GET | `/api/v1/analysis/jobs/{job_id}` | Job state/progress |
| DELETE | `/api/v1/analysis/jobs/{job_id}` | Request cancellation |
| GET | `/api/v1/analysis/runs/{analysis_id}` | Analysis metadata and lines |
| POST | `/api/v1/analysis/runs/{analysis_id}/explanations` | Generate explanation from evidence |
| GET | `/api/v1/analysis/runs/{analysis_id}/evidence` | Retrieve evidence graph slice |
| POST | `/api/v1/branches` | Create counterfactual branch |
| POST | `/api/v1/branches/{branch_id}/moves` | Append a legal move |
| POST | `/api/v1/branches/{branch_id}/analysis` | Analyse branch position |
| POST | `/api/v1/coach/sessions` | Create coach session |
| POST | `/api/v1/coach/sessions/{session_id}/messages` | Ask a position-scoped question |
| POST | `/api/v1/learning/notes` | Save learning note |
| GET | `/api/v1/learning/notes` | List notes |
| POST | `/api/v1/learning/thoughts` | Save reported thought (Release 2) |
| GET | `/api/v1/learning/profile` | Retrieve personal pattern profile (Release 2) |
| GET | `/api/v1/learning/reviews/due` | Get due exercises (Release 2) |
| POST | `/api/v1/learning/attempts` | Submit retrieval attempt (Release 2) |
| POST | `/api/v1/voice/sessions` | Create real-time session (Release 2) |
| POST | `/api/v1/integrations/lichess/import` | Import selected Lichess game (Release 3) |
| POST | `/api/v1/integrations/chesscom/import` | Import selected Chess.com game (Release 3) |
| POST | `/api/v1/privacy/export` | Request data export |
| DELETE | `/api/v1/privacy/account-data` | Request deletion workflow |

Full initial OpenAPI shape is in `contracts/openapi.yaml`.

## 6. Request/response examples

### Import PGN

Request:

```json
{
  "pgn": "[Event \\\"Example\\\"]\\n...",
  "source": "manual_upload",
  "display_name": "My rapid game"
}
```

Response `201`:

```json
{
  "game_id": "uuid",
  "status": "IMPORTED",
  "ply_count": 82,
  "warnings": [],
  "source": "manual_upload"
}
```

Invalid PGN returns `422` with a stable error code and parser diagnostics. Do not save a partial game unless the user explicitly chooses a supported partial-import mode.

### Submit analysis

Request:

```json
{
  "position_ref": { "game_id": "uuid", "ply": 48 },
  "profile": "STANDARD",
  "multipv": 3,
  "candidate_moves_uci": ["e2e4", "g1f3"],
  "idempotency_key": "client-generated-key"
}
```

Response `202`:

```json
{
  "job_id": "uuid",
  "status": "QUEUED",
  "status_url": "/api/v1/analysis/jobs/uuid",
  "events_url": "/api/v1/analysis/jobs/uuid/events"
}
```

### Job status

```json
{
  "job_id": "uuid",
  "status": "RUNNING",
  "stage": "VERIFYING_CANDIDATE_LINES",
  "progress_percent": null,
  "analysis_id": null,
  "updated_at": "2026-12-12T12:00:00Z"
}
```

`progress_percent` is null when a measured value is unavailable. Do not fabricate percentages.

### Explanation

The API returns a validated explanation object. See `schemas/explanation.schema.json`. Every claim contains an array of evidence IDs and a status such as `SUPPORTED`, `INTERPRETIVE`, `UNCERTAIN` or `REJECTED`.

## 7. Error contract

| HTTP | Code example | Meaning |
|---:|---|---|
| 400 | `INVALID_REQUEST` | Request structure invalid |
| 401 | `UNAUTHENTICATED` | Missing/invalid token |
| 403 | `FORBIDDEN` | User does not own resource or action not permitted |
| 404 | `RESOURCE_NOT_FOUND` | Resource absent or intentionally hidden for ownership safety |
| 409 | `IDEMPOTENCY_CONFLICT` | Same key used with different content |
| 413 | `UPLOAD_TOO_LARGE` | Input exceeds configured limit |
| 422 | `INVALID_PGN` / `ILLEGAL_MOVE` / `INVALID_FEN` | Domain validation failed |
| 429 | `RATE_LIMITED` | User or provider quota exceeded |
| 502 | `ENGINE_UNAVAILABLE` / `LLM_PROVIDER_ERROR` | External process/provider unavailable |
| 503 | `WORKER_UNAVAILABLE` | Analysis cannot be scheduled |
| 504 | `ANALYSIS_TIMEOUT` | Search budget exceeded |

## 8. API invariants

- All branch moves are legal at the branch's current position.
- Analysis requests are tied to an immutable position context and config.
- A new engine run never silently overwrites a previous run.
- Explanations are attached to a specific analysis and evidence set.
- The coach must resolve current active branch/position server-side; stale client identifiers are rejected or revalidated.
- Every resource query enforces owner scope.
- Long-running analysis never holds an HTTP request open.
