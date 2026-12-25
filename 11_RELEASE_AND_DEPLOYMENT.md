# 11 — Release and Deployment Plan

## 1. Release gates

### Internal Alpha

Required:
- PGN/FEN ingestion.
- Legal board navigation.
- Stockfish worker and job lifecycle.
- Candidate/PV output with provenance.
- One evidence-backed explanation flow.
- Basic owner-scoped storage.
- Unit/integration tests for core chess rules and analysis.

Do not invite external users if a legal line can be displayed incorrectly or user data ownership is not enforced.

### Release 1 — ChessMind Analysis

Required:
- All Release 1 FRs implemented and traced.
- Counterfactual branches.
- Evidence view.
- Position-aware text coach.
- Privacy and deletion controls.
- E2E test of import → select position → analyse → explain → replay evidence → create branch → save note.
- Production smoke tests passed.

### Release 2 — ChessMind Coach

Required:
- Thought Replay labelled as reported intent.
- Socratic levels.
- Player model confidence/sample-size guardrails.
- Fresh-position transfer exercise.
- Adaptive review scheduler tested.
- Voice consent, interruption and text fallback.

### Release 3 — ChessMind Studio

Required:
- Provider import adapters.
- Terms/licence review per source.
- Historical sample provenance and filters.
- Opening repertoire.
- Coach workspace and billing only after user/business validation.

## 2. Deployment topology

Initial topology:

- `web`: Next.js deployment.
- `api`: FastAPI container.
- `engine-worker`: separate container/image with pinned Stockfish binary and required source/licence notices.
- `postgres`: managed PostgreSQL.
- `object-storage`: optional audio/report exports.

Use one deployment region initially. Keep the API and worker close to the database. Do not expose Stockfish UCI port publicly.

## 3. Environment variables

Use a validated settings model. Example names only:

- `APP_ENV`
- `WEB_ORIGIN`
- `API_BASE_URL`
- `DATABASE_URL`
- `SUPABASE_JWKS_URL` or the selected auth issuer/JWKS configuration
- `STOCKFISH_PATH`
- `STOCKFISH_VERSION`
- `STOCKFISH_SHA256`
- `ENGINE_WORKER_CONCURRENCY`
- `ENGINE_DEFAULT_PROFILE`
- `LLM_PROVIDER`
- `LLM_MODEL`
- `LLM_API_KEY`
- `OBJECT_STORAGE_ENDPOINT`
- `OBJECT_STORAGE_BUCKET`
- `OBJECT_STORAGE_ACCESS_KEY`
- `OBJECT_STORAGE_SECRET_KEY`
- `SENTRY_DSN` or selected error-monitoring DSN

Never commit real secrets. Provide `.env.example` with placeholders only.

## 4. CI pipeline

On every pull request:

1. Formatting and lint.
2. Type checking (frontend and backend).
3. Unit tests.
4. Chess domain tests.
5. API schema validation.
6. Database migration check.
7. Backend integration tests with a test engine fixture or pinned engine.
8. Frontend build.
9. Dependency and secret scan.

On release branch:

1. Build immutable images.
2. Verify Stockfish binary hash/version and licence bundle.
3. Run migrations with backup/rollback plan.
4. Deploy API/web/worker.
5. Run health checks and smoke tests.
6. Verify one full PGN analysis job in production.
7. Confirm worker queue and error telemetry.

## 5. Production smoke test

- Sign in.
- Import a valid PGN.
- Attempt an invalid PGN and confirm safe error.
- Open a known ply.
- Request Standard analysis.
- Confirm the job becomes terminal.
- Verify PV is legal and engine provenance exists.
- Generate an explanation.
- Click a claim and replay its supporting line.
- Create a branch and confirm source game remains unchanged.
- Confirm another account cannot access the game.
- Request cancellation on a second job and confirm terminal state.

## 6. Backups and recovery

- Enable managed database backups before user launch.
- Test restoration, not only backup creation.
- Define object-storage retention for audio and exports.
- Keep engine/LLM analysis provenance independent from deploy image version.
- Make jobs recoverable after worker restarts; stale `RUNNING` jobs must be reconciled to retryable/failed state.

## 7. Launch checklist

- [ ] Domain and HTTPS configured.
- [ ] Production auth issuer/redirect URIs configured.
- [ ] CORS allowlist reviewed.
- [ ] Database backup and restore tested.
- [ ] Worker engine binary verified.
- [ ] Stockfish licence/source notices present where required.
- [ ] External provider terms and branding disclosures checked.
- [ ] Secrets absent from repository and browser bundle.
- [ ] Rate limits and analysis quotas configured.
- [ ] Privacy policy and deletion process available.
- [ ] Error and performance monitoring active.
- [ ] Public demo contains no real private user data.
- [ ] End-to-end smoke test passed against the deployed URL.
