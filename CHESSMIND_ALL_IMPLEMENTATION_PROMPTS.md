# P000 — Project-wide context and coding constitution

- **Phase:** Global
- **Feature/Epic:** Global
- **Prompt type:** Project context
- **Priority:** P0
- **Status:** READY — not executed

## A. Context
The product is ChessMind, an evidence-grounded post-game chess learning application. Treat the execution pack as the baseline.

## B. Objective
Load the source-of-truth constraints before doing any work.

## C. Scope and prerequisites
**In scope:** Confirm the stack and scope; list contradictions, missing decisions and repo-specific unknowns; state that Stockfish/LLM are not authoritative beyond their validated outputs; confirm no live-game assistance.

**Prerequisites:** Read `00_PROJECT_CONTROL.md`, PRD, architecture, data/API, evidence spec, phase plan, test plan and risk register. No coding is authorised by this prompt.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
Do not add technologies or features. Do not state that code exists. If a conflict is found, report it with the document and section.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
A concise implementation brief and list of unresolved blockers.

## H. Acceptance criteria
The assistant confirms the key invariants and does not make architectural changes.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop if a source document is missing or materially inconsistent.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P001 — Inspect the existing repository and produce a change plan

- **Phase:** PH-01
- **Feature/Epic:** E01
- **Prompt type:** Implementation / verification
- **Priority:** P0
- **Status:** READY — not executed

## A. Context
The architecture proposes a Next.js frontend, FastAPI backend, PostgreSQL and a Stockfish worker. Existing repository structure is unknown.

## B. Objective
Understand the actual starting point before creating or editing files.

## C. Scope and prerequisites
**In scope:** Report current stack and versions; identify existing app entry points; identify working behavior; map existing modules against proposed architecture; list gaps; propose minimal file changes and migration sequence. Do not implement features in this prompt.

**Prerequisites:** Read repository tree, manifests, lockfiles, environment examples, docs, tests, CI and current git status. Do not assume a blank repo.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
Preserve working code. No package upgrades or directory-wide rewrites. Do not print secrets found in environment files.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
Repository audit, architecture fit report, risk list and ordered implementation plan.

## H. Acceptance criteria
All relevant existing files are inspected; no files changed; recommendations are specific and repo-grounded.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop if repository is inaccessible, dirty state is unexplained, or current architecture conflicts materially; report evidence.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P002 — Establish application scaffolding and the design-token foundation

- **Phase:** PH-01
- **Feature/Epic:** E01
- **Prompt type:** Implementation / verification
- **Priority:** P0
- **Status:** READY — not executed

## A. Context
Use existing repository conventions identified by P001. Frontend: Next.js App Router/React/TypeScript/Tailwind. Backend: FastAPI/Pydantic.

## B. Objective
Create or align the web/API service scaffolding and establish the Midnight Atelier design system.

## C. Scope and prerequisites
**In scope:** Implement only missing scaffolding; add API health endpoint; add typed client configuration; add theme tokens, typography scale, spacing, focus styles and reduced-motion base; create a minimal app shell with navigation placeholders only for active Release 1 pages; add `.env.example`; add formatting/lint/type-check scripts.

**Prerequisites:** P001 report approved; package/runtime versions selected and pinned.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
Do not implement chess logic or fake dashboard metrics. Use original visual assets. Do not introduce component libraries without justification.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
Runnable web and API apps; documented local start commands; theme tokens; health endpoint; CI-ready scripts.

## H. Acceptance criteria
Clean install/build succeeds; web renders; API health returns healthy; dark theme tokens are centrally defined; no secrets in repo.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop if existing stack makes the proposed setup incompatible; present an ADR rather than replacing the stack.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P003 — Create database migrations and the authentication/ownership boundary

- **Phase:** PH-01
- **Feature/Epic:** E01
- **Prompt type:** Implementation / verification
- **Priority:** P0
- **Status:** READY — not executed

## A. Context
Use the schema proposal in `database/schema.sql`; auth provider remains configurable but must expose verifiable JWTs.

## B. Objective
Provide durable persistence and secure user ownership.

## C. Scope and prerequisites
**In scope:** Implement SQLAlchemy models, Alembic migrations, DB health check, JWT verification middleware/dependency, current-user context and repository methods that always scope private records by authenticated owner. Add profile model and safe demo/sample-game route if needed.

**Prerequisites:** P002 complete; database instance available; auth issuer/JWKS settings known.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
Never trust owner_id from payload. Keep secrets server-side. Use least privilege. Do not build custom password storage unless separately approved. Document how the selected auth provider signs tokens.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
Migrations, models, auth dependency, owner-scoped query examples, `.env.example` updates and tests.

## H. Acceptance criteria
Migration upgrade/downgrade tested; invalid/expired token rejected; cross-user reads/writes denied; no secret exposed in frontend build.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop if the chosen auth provider or JWT claim format is unknown; do not guess the issuer or signing algorithm.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P004 — Implement the chess domain and robust PGN/FEN ingestion

- **Phase:** PH-02
- **Feature/Epic:** E02
- **Prompt type:** Implementation / verification
- **Priority:** P0
- **Status:** READY — not executed

## A. Context
Backend authoritative chess domain; use the approved chess library after licence review. Preserve the original PGN.

## B. Objective
Create canonical game and position records with legal move validation.

## C. Scope and prerequisites
**In scope:** Implement PGN parsing, game headers, SAN/UCI sequence, ply indexing, FEN snapshots, side-to-move, clocks/castling/en-passant and repetition context; implement FEN input; validate every move; return structured parser diagnostics; persist atomically. Limit upload bytes and parser time.

**Prerequisites:** P003 complete; dependency licence decision recorded.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
Do not silently truncate or partially save invalid PGNs. Treat comments/headers as untrusted. Do not key positions only by piece placement.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
Domain models/services, import endpoints, migrations if needed, fixture PGNs/FENs and validation documentation.

## H. Acceptance criteria
Tests cover castling, en passant, promotion, illegal move, malformed PGN, annotations, terminal states and same FEN with different repetition histories. Original PGN is preserved.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop on uncertain variant/rule semantics, parser vulnerability, or unresolved licence conflict.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P005 — Build the interactive board, move list and position navigation

- **Phase:** PH-02
- **Feature/Epic:** E02
- **Prompt type:** Implementation / verification
- **Priority:** P0
- **Status:** READY — not executed

## A. Context
Use the board package selected after licence/version review; backend remains authoritative for stored moves.

## B. Objective
Let a user inspect every position from an imported game.

## C. Scope and prerequisites
**In scope:** Implement board renderer, coordinates, orientation, legal drag/click interactions for private analysis, move list, next/previous navigation, selected ply, current FEN display and keyboard alternative. Sync selected position ID and move number.

**Prerequisites:** P004 complete; frontend contract for game/position response available.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
Board component must not run Stockfish or invent recommended moves. Do not copy a competitor’s visual identity or sound. Respect reduced motion.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
Reusable board component, move list, navigation controls and loading/empty/error states.

## H. Acceptance criteria
E2E verifies board equals server position at every selected ply; illegal move rejected; mobile/tablet board remains usable; keyboard navigation works.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop if frontend and backend disagree on move notation/ply indexing; resolve contract before proceeding.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P006 — Implement the Stockfish UCI process supervisor

- **Phase:** PH-03
- **Feature/Epic:** E03
- **Prompt type:** Implementation / verification
- **Priority:** P0
- **Status:** READY — not executed

## A. Context
Engine process is not exposed over a public network. Search results are immutable and include provenance.

## B. Objective
Run pinned Stockfish safely as an isolated worker process.

## C. Scope and prerequisites
**In scope:** Implement UCI startup/handshake, readiness, new game/reset, position command, option configuration, search limits, stdout parser, stderr capture, timeout, cancellation signal, graceful shutdown and worker health. One engine process per worker initially.

**Prerequisites:** P004 complete; exact Stockfish artifact/version/network files selected; licence review and binary hashes recorded.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
No shell interpolation from user inputs. Only allowlisted options. Do not use unbounded `go infinite`. Keep UCI output internal.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
Engine adapter, settings model, health check, pinned build metadata and unit/integration tests.

## H. Acceptance criteria
Known fixture positions return parseable info; process restarts after crash; timeout terminates search; all search config and binary hashes recorded.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop if the available binary cannot be licensed for the intended distribution or if UCI protocol assumptions fail.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P007 — Implement durable asynchronous analysis jobs

- **Phase:** PH-03
- **Feature/Epic:** E03
- **Prompt type:** Implementation / verification
- **Priority:** P0
- **Status:** READY — not executed

## A. Context
Use PostgreSQL job rows and row-lock/skip-locked worker claiming for initial scale.

## B. Objective
Connect API requests to bounded worker execution and persisted results.

## C. Scope and prerequisites
**In scope:** Implement job create/claim/update state machine, idempotency key, profile mapping, bounded retries, cancellation, stale-running reconciliation, job status endpoint and event streaming/polling. Persist engine results only after validation.

**Prerequisites:** P006 complete; DB schema and worker process available.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
Never hold a normal HTTP request open during deep analysis. Do not fabricate progress percentages. Do not allow duplicate jobs to exhaust compute.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
Job service, worker loop, migrations, API routes, cancellation flow and operational docs.

## H. Acceptance criteria
Tests cover duplicate submission, invalid profile, worker restart, cancelled queued/running job, retry limit, engine timeout and result commit failure.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop if job claiming can race or produce duplicate active execution without an explicit safe lock strategy.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P008 — Implement candidate and played-move comparison

- **Phase:** PH-04
- **Feature/Epic:** E04
- **Prompt type:** Implementation / verification
- **Priority:** P0
- **Status:** READY — not executed

## A. Context
Initial MultiPV finds candidates; follow-up fixed-root searches compare candidate moves more fairly. Scores are normalised to White’s perspective.

## B. Objective
Compare the move played with strong alternatives under transparent search settings.

## C. Scope and prerequisites
**In scope:** Implement MultiPV candidate extraction; force-root searches for played move and selected candidates; record score type, bound, perspective, depth, nodes, time and config; validate every PV; mark comparison quality based on comparable budgets. Handle mate scores separately.

**Prerequisites:** P007 complete; score and line schema established.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
Do not compare centipawn and mate scores as same numeric scale. Do not label a move “blunder” from shallow search alone.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
Candidate-analysis service, comparison result schema and fixture benchmark.

## H. Acceptance criteria
Tests verify score perspective, mate values, bounds, root move legality, PV legality and “incomparable budget” label.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop if engine returns incomplete or illegal PV and no safe recovery path exists.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P009 — Build the Critical Moment Finder

- **Phase:** PH-04
- **Feature/Epic:** E04
- **Prompt type:** Implementation / verification
- **Priority:** P0
- **Status:** READY — not executed

## A. Context
Critical moments are heuristic recommendations, not objective proof of human error.

## B. Objective
Identify a small set of positions that are worth studying.

## C. Scope and prerequisites
**In scope:** Implement explainable scoring from move evaluation change, tactical/mate change, missed opportunity and position context. Return at most a configurable shortlist (default 3–7) with reason, score components and confidence. Allow user tuning/hide.

**Prerequisites:** P008 complete; game position list and comparison results available.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
Account for side perspective and mate transitions. Avoid treating every small score fluctuation as a key moment. Do not make psychological diagnoses.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
Critical-moment service, thresholds/config docs and curated tests.

## H. Acceptance criteria
Fixtures produce plausible shortlist; every item has a traceable reason; low-confidence candidates are labelled; no fixed universal threshold is hard-coded without documentation.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop if the evaluation data is incomparable or the scoring heuristic cannot be explained.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P010 — Implement deterministic chess feature extraction

- **Phase:** PH-05
- **Feature/Epic:** E05
- **Prompt type:** Implementation / verification
- **Priority:** P0
- **Status:** READY — not executed

## A. Context
Only deterministic features with explicit computation definitions may be labelled measured/verified.

## B. Objective
Produce typed, testable board and line features for the evidence graph.

## C. Scope and prerequisites
**In scope:** Implement material count, piece/king locations, check state, legal attacks, attackers/defenders, hanging-piece candidates, pawn structure descriptors, open/semi-open files, passed/isolated/doubled pawns where definitions are explicit, mobility proxies and line before/after differences. Each feature includes method/version and evidence.

**Prerequisites:** P008 complete; board domain and line validation available.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
Do not let a simple occupancy rule assert “good outpost”, “prophylaxis” or “winning attack”. Complex strategic labels remain interpretations.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
Typed feature models, extractor modules and unit fixtures.

## H. Acceptance criteria
Every feature has deterministic expected output on curated FENs; property tests for invariants; uncertain motifs are returned as candidates, not facts.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop when a proposed feature has no precise definition or cannot be validated.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P011 — Implement evidence graph persistence and query contracts

- **Phase:** PH-05
- **Feature/Epic:** E05
- **Prompt type:** Implementation / verification
- **Priority:** P0
- **Status:** READY — not executed

## A. Context
Use PostgreSQL node/edge tables initially. Keep evidence private to the owning user/game.

## B. Objective
Connect positions, moves, lines, features and claims with typed evidence references.

## C. Scope and prerequisites
**In scope:** Implement node types, edge types, provenance fields, unique constraints, ownership checks, evidence graph builder and query methods. Support supports/contradicts/follows/compares/illustrates/instance-of relationships.

**Prerequisites:** P010 complete; data model approved.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
No untyped free-form JSON as the only source of truth. Preserve source engine and feature versions. Do not add graph DB.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
Migrations, Pydantic contracts, repository and graph integrity tests.

## H. Acceptance criteria
All referenced nodes exist; edge types validated; cross-owner references rejected; graph can be rebuilt for a fixture analysis.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop if schema cannot express conflicting or multiple supporting evidence without data loss.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P012 — Create explanation schema and provider-neutral LLM adapter

- **Phase:** PH-06
- **Feature/Epic:** E06
- **Prompt type:** Implementation / verification
- **Priority:** P0
- **Status:** READY — not executed

## A. Context
The LLM is a verbalisation/teaching layer, not the chess authority.

## B. Objective
Generate structured natural-language explanations from a bounded evidence package.

## C. Scope and prerequisites
**In scope:** Define JSON schema/Pydantic output; create provider interface; implement one selected provider; pass only relevant engine lines/features/claim candidates; generate beginner/intermediate/advanced text; include evidence IDs and uncertainty; validate response schema and size.

**Prerequisites:** P011 complete; evidence bundle documented; provider credential/config available for integration tests.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
Never ask model to calculate a best move from raw FEN. No direct database or arbitrary external tool access. Do not send private game/audio data unless policy/settings permit.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
LLM adapter, prompt versioning, schema tests, provider stub and cost/latency metrics.

## H. Acceptance criteria
Malformed JSON rejected; model response cannot introduce a legal line unless server validates it; provider failures have safe fallback; same evidence can render different teaching depths.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop if output schema is not enforceable or no evidence bundle is available.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P013 — Implement independent claim validation and abstention

- **Phase:** PH-06
- **Feature/Epic:** E06
- **Prompt type:** Implementation / verification
- **Priority:** P0
- **Status:** READY — not executed

## A. Context
Schema-valid text is not verified. Claim class determines validation method.

## B. Objective
Validate every generated claim before display.

## C. Scope and prerequisites
**In scope:** Implement hard checks for evidence IDs, move legality, material, attack, check/mate, evaluation perspective, source provenance and ownership. Implement soft-status handling for strategic interpretations; downgrade/omit unsupported claims; log validator reasons.

**Prerequisites:** P012 complete; claim/evidence models available.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
Never auto-upgrade interpretations to facts. No numeric confidence unless calibrated.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
Validator service, result statuses, audit logging and adversarial fixtures.

## H. Acceptance criteria
Made-up moves and IDs rejected; score perspective mismatch caught; unsupported confident claims omitted/downgraded; insufficient evidence yields explicit abstention.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop if the validator is only checking JSON shape and not the underlying chess claim.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P014 — Implement the Analysis Workspace

- **Phase:** PH-07
- **Feature/Epic:** E07
- **Prompt type:** Implementation / verification
- **Priority:** P0
- **Status:** READY — not executed

## A. Context
Follow UX-003 and Midnight Atelier design tokens.

## B. Objective
Integrate board, evaluation, move list, critical moments and contextual explanation panels.

## C. Scope and prerequisites
**In scope:** Build desktop-first responsive layout; board 60–65% and contextual panel 35–40% on wide screens; panel modes Explain/Compare/Ask/Remember; status stages; critical-moment timeline; selected branch and engine provenance disclosure; No-Spoiler Mode that hides engine lines until attempt/reveal; a visible strongest-defence entry point.

**Prerequisites:** P005, P009 and P013 complete; API contracts stable.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
No fabricated stats or placeholder analytics in production. No default generic dashboard style. Maintain accessible states.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
Workspace route/components, responsive behavior and story/test fixtures.

## H. Acceptance criteria
A user can load an imported game and inspect a selected position; panel updates to correct position; layout works at representative viewports; no stale analysis shown.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop if backend data contracts are unstable; do not create local fake analysis logic.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P015 — Implement claim-to-board evidence replay

- **Phase:** PH-07
- **Feature/Epic:** E07
- **Prompt type:** Implementation / verification
- **Priority:** P0
- **Status:** READY — not executed

## A. Context
Claims reference evidence nodes and validated lines.

## B. Objective
Make explanation claims inspectable on the board.

## C. Scope and prerequisites
**In scope:** On claim click, retrieve evidence, highlight squares/arrows with labels, navigate supporting line and show evidence type/status. Support multiple evidence items and contradictions. Clear highlights when position/branch changes.

**Prerequisites:** P011, P013 and P014 complete.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
Do not invent highlight squares from prose. Every highlight must map to stored evidence. Respect reduced motion.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
Evidence UI components, evidence-to-highlight mapping and E2E tests.

## H. Acceptance criteria
Each displayed highlight comes from evidence metadata; claim click navigates to a legal line; stale highlights clear on branch change.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop if the evidence record lacks a deterministic visual mapping; show text evidence instead of guessing.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P016 — Implement immutable counterfactual branches and comparison

- **Phase:** PH-07
- **Feature/Epic:** E07
- **Prompt type:** Implementation / verification
- **Priority:** P0
- **Status:** READY — not executed

## A. Context
Branch structure is immutable; moves append to a separate branch record.

## B. Objective
Allow user to explore alternate moves without altering the imported game.

## C. Scope and prerequisites
**In scope:** Create branch from position; validate root candidate; append legal moves; preserve parent link; request branch-specific analysis; compare candidate/branch results with budget metadata; support branch deletion/archive without source game mutation.

**Prerequisites:** P008 and P014 complete; branch schema ready.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
Never overwrite parent game moves. Do not show false direct score comparison when budgets differ.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
Branch APIs, branch UI, move tree and persistence tests.

## H. Acceptance criteria
Source PGN unchanged after any branch operation; branches reopen correctly; invalid moves rejected; branches retain independent analysis IDs.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop on data model that cannot preserve parent and branch history.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P017 — Implement position-aware text coach and tool orchestration

- **Phase:** PH-07
- **Feature/Epic:** E07
- **Prompt type:** Implementation / verification
- **Priority:** P0
- **Status:** READY — not executed

## A. Context
The coach sees current game, position, branch, side-to-move, analysis IDs and teaching level. Tool calls are allowlisted.

## B. Objective
Let users ask natural-language questions about the exact selected position/branch.

## C. Scope and prerequisites
**In scope:** Create session/message APIs; resolve context server-side; add tools for current position, existing analysis, bounded branch analysis, strongest verified opponent response (Opponent’s Best Objection), threats/features, explanation retrieval and saved note; require tool argument schemas and authorization; return concise answer with evidence IDs.

**Prerequisites:** P012–P016 complete; session and turn persistence ready.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
No arbitrary SQL, shell, external URL or unrestricted engine access. Reject stale context. PGN text is untrusted.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
Coach orchestrator, tool registry, UI panel and tests.

## H. Acceptance criteria
A follow-up question uses correct branch; unauthorized IDs rejected; answer references evidence; unavailable evidence leads to bounded analysis or abstention.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop if context is ambiguous or the model can execute arbitrary tools.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P018 — Implement saved learning notes

- **Phase:** PH-07
- **Feature/Epic:** E07
- **Prompt type:** Implementation / verification
- **Priority:** P0
- **Status:** READY — not executed

## A. Context
Notes are private, user-owned and independently editable/deletable.

## B. Objective
Let users save a useful lesson with links to its exact position and evidence.

## C. Scope and prerequisites
**In scope:** Implement create/list/update/delete note APIs; capture game, position, branch and evidence references; add UI save/edit/delete flow; support search/filter by date or concept later.

**Prerequisites:** P003 and P014 complete.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
Do not store full transcript/audio by default. Do not allow a note to reference another user’s evidence.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
Note model/migration, API, UI and CRUD tests.

## H. Acceptance criteria
Owner isolation and CRUD pass; invalid evidence refs rejected; note survives refresh; deletion removes or safely detaches links per policy.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop if note ownership cannot be enforced.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P019 — Implement Thought Replay as reported intent capture

- **Phase:** PH-08
- **Feature/Epic:** E08
- **Prompt type:** Implementation / verification
- **Priority:** P1
- **Status:** READY — not executed

## A. Context
This is user-reported recollection, not a recording of internal thought.

## B. Objective
Capture what the user says they intended and compare it with engine evidence.

## C. Scope and prerequisites
**In scope:** Create text-first thought record flow; capture an optional 1–5 confidence rating before engine reveal; extract proposed move, strategic/tactical goal, expected opponent response and uncertainty; allow user to edit extracted summary; link to position/branch; compare reported reasoning with validated candidate results; present Move Quality separately from Decision Quality and only score reasoning the user explicitly supplied.

**Prerequisites:** P017 complete; privacy controls and thought-record schema ready.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
Never label content as what the user objectively thought. No raw audio in this prompt. User can delete record.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
Thought API, extraction contract, comparison view and privacy tests.

## H. Acceptance criteria
UI uses “reported thinking/recollection”; user edits/removes record; extracted ideas map to evidence or remain hypothesis; no invented intent is persisted.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop if model cannot distinguish reported content from system inference.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P020 — Implement Socratic coaching levels

- **Phase:** PH-08
- **Feature/Epic:** E08
- **Prompt type:** Implementation / verification
- **Priority:** P1
- **Status:** READY — not executed

## A. Context
Levels: question, directional hint, important piece/square, decisive idea, full explanation.

## B. Objective
Let users choose how much help they receive before the full answer.

## C. Scope and prerequisites
**In scope:** Implement user-selected help level and state progression; generate one question/hint from current evidence; maintain conversation stage; reveal full explanation only when user asks or reaches the chosen level; add non-Socratic direct mode.

**Prerequisites:** P019 complete; coach context and evidence retrieval work.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
Do not withhold answer in a frustrating loop; always permit “show full answer”. Questions must be grounded in actual position.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
Socratic state model, UI controls and progression tests.

## H. Acceptance criteria
Correct level is respected; hint does not leak full answer; direct answer available; branch/position context remains correct.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop if hint content is generated without evidence context.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P021 — Implement error taxonomy and confidence-aware player profile

- **Phase:** PH-09
- **Feature/Epic:** E09
- **Prompt type:** Implementation / verification
- **Priority:** P1
- **Status:** READY — not executed

## A. Context
Profile must be contextualised by time control, colour, opponent level and position class.

## B. Objective
Summarise repeated observations without over-diagnosing the player.

## C. Scope and prerequisites
**In scope:** Create categories (tactical oversight, threat recognition, calculation, candidate selection, strategic judgement, defensive judgement, endgame, time management); store observations with provenance/context; calculate counts and conservative confidence labels; enforce minimum sample and consistency rules; show evidence list; add Daily Chess Insight only when a supported action can be derived; use clock data only when source records are reliable.

**Prerequisites:** P019 and P020 complete; observation taxonomy reviewed.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
No fixed 0–100 skill scores without validated calibration. A single game cannot establish a stable trait. Do not merge bullet and classical context without controls.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
Profile service, snapshots, API and benchmark tests.

## H. Acceptance criteria
Insufficient sample shows “emerging” or “not enough evidence”; each insight links to game positions; profile updates are reproducible.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop if profile inference is based only on LLM-generated labels without validated observations.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P022 — Implement concept memory and adaptive review scheduling

- **Phase:** PH-09
- **Feature/Epic:** E09
- **Prompt type:** Implementation / verification
- **Priority:** P1
- **Status:** READY — not executed

## A. Context
Use a transparent initial scheduling algorithm; do not claim a validated FSRS model unless implemented and calibrated.

## B. Objective
Turn recurring mistakes into inspectable learning concepts and review dates.

## C. Scope and prerequisites
**In scope:** Track concept status, observation count, attempts, correctness, hint use, explanation quality, last review and due date; implement deterministic interval update; expose rationale for next due review; allow user to dismiss/edit schedule.

**Prerequisites:** P021 complete; concept taxonomy and attempt model ready.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
Correct move alone does not equal mastery. Avoid addictive streak pressure. Do not generate duplicate concepts for synonyms.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
Concept/review tables, scheduler, APIs and tests.

## H. Acceptance criteria
Given same attempt history, schedule is deterministic; hint dependency affects mastery; duplicate concept merge is auditable; user controls remain available.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop if scheduling rules are undocumented or cannot be tested.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P023 — Implement fresh-position transfer exercises

- **Phase:** PH-09
- **Feature/Epic:** E09
- **Prompt type:** Implementation / verification
- **Priority:** P1
- **Status:** READY — not executed

## A. Context
Exercise position must not be the exact position used to teach the concept.

## B. Objective
Measure whether the user can apply a learned idea in a different position.

## C. Scope and prerequisites
**In scope:** Select a new position tied to one concept; hide engine answer; collect move and optional verbal/text reason; evaluate move and reasoning separately; provide evidence-based feedback; update attempt and review state; add position-difference/Time Machine views only from validated before/after state features.

**Prerequisites:** P022 complete; curated exercise pool exists with validated labels.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
Never fabricate exercises that lack a validated answer/evidence. Do not confuse move accuracy with concept transfer.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
Exercise service/UI, curated fixtures and transfer metric definition.

## H. Acceptance criteria
Exercise is a distinct position; no-spoiler mode works; move and reasoning scores separate; response updates scheduler.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop if a fresh position cannot be sourced and validated.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P024 — Implement secure Realtime voice session initialization

- **Phase:** PH-10
- **Feature/Epic:** E10
- **Prompt type:** Implementation / verification
- **Priority:** P1
- **Status:** READY — not executed

## A. Context
Follow current provider GA WebRTC/session docs at implementation time.

## B. Objective
Add a browser voice session without exposing standard provider credentials.

## C. Scope and prerequisites
**In scope:** Create server endpoint to establish Realtime session or mint ephemeral client credential; validate authenticated user and usage quota; bind session to user/session context; log non-sensitive session metadata; implement frontend mic permission and visible state.

**Prerequisites:** P017 and P019 complete; provider account and security configuration approved.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
Never ship standard API key to browser. Do not let voice model call engine directly. Review data handling and retention.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
Voice gateway, client hook and credential flow tests.

## H. Acceptance criteria
Browser receives only short-lived credential/session data; unauthorized user denied; expired session handled; mic status clearly visible.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop if provider API shape has changed or credential flow cannot be verified against current official docs.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P025 — Integrate voice coach, board context and interruption

- **Phase:** PH-10
- **Feature/Epic:** E10
- **Prompt type:** Implementation / verification
- **Priority:** P1
- **Status:** READY — not executed

## A. Context
Voice is another interface to the same tool-controlled coach, not a second chess brain.

## B. Objective
Connect speech conversation to the existing coach tool system and active board branch.

## C. Scope and prerequisites
**In scope:** Sync current position/branch context when session starts and on context switch; support interruption/barge-in; preserve text transcript; route chess questions through server tool allowlist; support disconnect and text fallback; add opt-in audio/transcript retention controls.

**Prerequisites:** P024 complete; text coach tool registry stable.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
Never let speech output invent a chess line. No silent recording. Do not save raw audio without explicit choice.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
Voice UI, context bridge, interruption tests and retention settings.

## H. Acceptance criteria
Interrupt stops coach audio; board context matches active branch; transcript policy works; user can continue in text after disconnect.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop if the voice session can operate on stale context without detection.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P026 — Create external data-source and licensing provenance registry

- **Phase:** PH-11
- **Feature/Epic:** E11
- **Prompt type:** Implementation / verification
- **Priority:** P2
- **Status:** READY — not executed

## A. Context
Different datasets/endpoints can have different licences and usage limits.

## B. Objective
Record where every imported or displayed external game/example came from and under what terms.

## C. Scope and prerequisites
**In scope:** Create data source records with provider, endpoint/dataset, licence/terms URL, access date, permitted use summary, attribution requirement, cache policy, retention and imported record references. Add approval status before source ingestion.

**Prerequisites:** P003 complete; current legal/terms research recorded.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
Do not assume an API’s availability grants redistribution or bulk dataset rights.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
Data-source model, admin/config registry and tests.

## H. Acceptance criteria
Every external import is linked to approved source and provenance; unapproved source cannot be ingested in production.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop if source terms cannot be determined or commercial reuse is unclear.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P027 — Implement Lichess import and opening-explorer adapter

- **Phase:** PH-11
- **Feature/Epic:** E11
- **Prompt type:** Implementation / verification
- **Priority:** P2
- **Status:** READY — not executed

## A. Context
Use official API; serial request queue; obey 429 guidance.

## B. Objective
Import selected user games and query approved explorer data via documented API endpoints.

## C. Scope and prerequisites
**In scope:** Implement provider adapter, OAuth/token storage if required, selected-game import, normalisation, cache and serial rate control; after 429 pause at least 60 seconds; record endpoint, request time, source provenance and attribution rules.

**Prerequisites:** P026 complete; selected endpoints and permission scope approved.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
No scraping, undocumented endpoints or uncontrolled parallel requests.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
Lichess adapter, import UI and contract/rate-limit tests.

## H. Acceptance criteria
Duplicate imports idempotent; 429 behavior obeyed; provider errors actionable; source provenance preserved.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop if API terms/endpoint behavior differs from current documentation.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P028 — Implement Chess.com published-data import adapter

- **Phase:** PH-11
- **Feature/Epic:** E11
- **Prompt type:** Implementation / verification
- **Priority:** P2
- **Status:** READY — not executed

## A. Context
Respect current PubAPI and IP requirements.

## B. Objective
Import public game data through Chess.com PubAPI in an independent ChessMind application.

## C. Scope and prerequisites
**In scope:** Implement read-only API adapter, player/game archive discovery, selected PGN retrieval, cache behavior, serial request queue and source attribution; respect 12-hour refresh behavior where documented and handle 429.

**Prerequisites:** P026 complete; non-affiliation disclosure and endpoint/cache behavior approved.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
No scraping, undocumented endpoints, browser extension injection, or live-game engine assistance. Do not copy Chess.com UI or assets.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
Chess.com adapter, import UI, disclosure copy and tests.

## H. Acceptance criteria
Import is read-only and repeat-safe; errors/rate limits handled; product non-affiliation disclosure present; no engine browser extension behavior.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop if API terms, endpoint availability or IP use are uncertain.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P029 — Implement curated historical position retrieval

- **Phase:** PH-11
- **Feature/Epic:** E11
- **Prompt type:** Implementation / verification
- **Priority:** P2
- **Status:** READY — not executed

## A. Context
Start with a small approved dataset; position similarity initially uses structured descriptors.

## B. Objective
Find historical master examples and clearly distinguish practice from engine truth.

## C. Scope and prerequisites
**In scope:** Implement filtering by opening/structure/material/side-to-move and source; retrieve matching games/positions; show sample size, rating range, time period, filter and source; show historical move and current engine line as separate panels.

**Prerequisites:** P026–P028 complete; a legally approved sample with metadata exists.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
Do not imply master intent without annotation. Do not use popularity as optimality. Avoid embeddings until retrieval benchmark justifies them.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
Historical query module, UI and sample quality evaluation.

## H. Acceptance criteria
Every result has provenance; small samples are labelled; historical and engine evidence remain separate; no unlicensed game is displayed.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop if source licence does not permit intended storage/display.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P030 — Perform security, privacy and dependency hardening

- **Phase:** PH-12
- **Feature/Epic:** E12
- **Prompt type:** Implementation / verification
- **Priority:** P0
- **Status:** READY — not executed

## A. Context
Use security requirements and data provenance register.

## B. Objective
Audit the app for common security, privacy, ownership and licensing failures.

## C. Scope and prerequisites
**In scope:** Run threat review; test authentication/authorization; cross-user isolation; upload limits; XSS/CSRF/CORS; secrets scan; dependency/SBOM; model prompt injection; log redaction; data export/delete; retention; stockfish notices/source package; backup policy.

**Prerequisites:** Core Release 1 features implemented.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
Do not mark a check passed without evidence. Do not weaken a security control to make a test pass.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
Security report, defect register, remediation prompts and licence inventory.

## H. Acceptance criteria
No critical security defects open; high defects fixed or formally waived; deletion and export tested; legal review items identified.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop release on cross-user data exposure, secret leakage or unresolved critical licensing issue.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P031 — Add observability and measure performance/cost

- **Phase:** PH-12
- **Feature/Epic:** E12
- **Prompt type:** Implementation / verification
- **Priority:** P1
- **Status:** READY — not executed

## A. Context
Metrics must reflect actual timings and not fabricate progress.

## B. Objective
Measure user-facing latency, worker health and compute/provider cost.

## C. Scope and prerequisites
**In scope:** Add structured logs with request/job IDs, worker health checks, queue age, job duration, engine nodes/time, cache hit rate, provider latency/tokens/audio minutes and error rates; benchmark target hardware.

**Prerequisites:** Analysis jobs, API and workspace implemented.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
Do not log private PGN/transcripts by default. Do not add distributed tracing vendor without reason.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
Dashboards or exportable metrics, alerts and performance report.

## H. Acceptance criteria
Can diagnose a failed job by ID; queue saturation visible; latency measured at p50/p95; cost per analysed game calculable.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop if telemetry captures sensitive data without retention/purpose controls.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P032 — Configure CI/CD and deploy the approved release

- **Phase:** PH-12
- **Feature/Epic:** E12
- **Prompt type:** Implementation / verification
- **Priority:** P0
- **Status:** READY — not executed

## A. Context
Topology: web, API, engine worker and managed PostgreSQL; no public UCI port.

## B. Objective
Deploy a working production environment and verify it end-to-end.

## C. Scope and prerequisites
**In scope:** Create build pipeline, immutable images, migrations, environment validation, CORS/HTTPS, health checks, backups, worker startup checks and production smoke test. Verify engine binary hash and licence artifacts.

**Prerequisites:** Release scope implemented; deployment provider and secrets available.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
Do not claim deployment works until public URL is tested. Never commit secrets. No Kubernetes by default.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
CI/CD config, deployment docs, `.env.example`, runbook and public release URL.

## H. Acceptance criteria
Public URL loads; import/analyse/explain/replay/branch works; DB persists; worker healthy; cross-user isolation test passes.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop if production secrets, domain, DB or licence artifacts are unavailable.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.


---

# P033 — Conduct the independent final project audit

- **Phase:** PH-12
- **Feature/Epic:** E12
- **Prompt type:** Implementation / verification
- **Priority:** P0
- **Status:** READY — not executed

## A. Context
Use PRD, API contracts, UI spec, test plan, known defect register and deployed system.

## B. Objective
Audit the deployed product against every approved requirement.

## C. Scope and prerequisites
**In scope:** Check each FR/NFR, inspect source/diffs, run unit/integration/E2E/security/accessibility tests, inspect production journey, review license/provenance/privacy, review docs, record all gaps and limitations.

**Prerequisites:** P032 complete and evidence available.

**Out of scope:** Any feature not explicitly named in this prompt. Do not opportunistically expand the product.

## D. Repository inspection and implementation sequence
1. Inspect the actual repository, relevant modules, tests, lockfiles, runtime versions and git status before editing.
2. Map the requested work to existing files. Do not invent file paths. If the repository is empty, propose a minimal layout consistent with the approved architecture.
3. State the planned files and interfaces to be created/changed. Identify compatibility and migration risks.
4. Implement the scope in small, reviewable changes. Preserve working functionality.
5. Add the required tests before declaring the task complete.
6. Run the relevant test suite and inspect the diff.
7. Update the documentation, tracker and decision log if an approved decision changed.

## E. Constraints
Do not accept a coding agent’s self-evaluation as proof. Do not mark mandatory requirements verified without evidence.

- Do not change a public API or database contract without documenting and updating dependent modules/tests.
- Do not add a dependency without explaining its need, maintenance status, licence and security impact.
- Do not hard-code credentials, owner IDs, local paths or fake provider responses in production code.
- Use typed inputs/outputs at module boundaries.
- Do not claim tests passed unless the command was actually run and its result inspected.

## F. Testing requirements
- Unit tests for the new domain behavior and edge cases.
- Integration tests for each changed service boundary.
- Negative tests for invalid input, permission failures and service failures.
- Regression tests for any existing behavior touched.
- For UI work, verify loading, empty, error, success, keyboard and responsive states.
- For chess/AI work, use legal fixtures and verify evidence provenance.

## G. Expected deliverables
Final traceability matrix, audit report, defect list, deployment evidence and limitations.

## H. Acceptance criteria
Every mandatory requirement has evidence or is clearly marked incomplete/deferred; zero unapproved critical gaps.

## I. Completion report
Return: (1) behavior implemented, (2) files created/modified/deleted, (3) dependencies changed and licence, (4) migrations/environment variables, (5) exact commands run, (6) tests passed/failed/not run, (7) evidence links/screenshots/API outputs, (8) known gaps, (9) deviations/change requests, and (10) next ready prompt.

## J. Stop conditions
Stop final sign-off if production evidence or source repository is unavailable.

Also stop if the actual repository conflicts materially with the baseline, a required contract is missing, a migration could destroy data, a security/privacy boundary is unclear, or the task requires an unapproved scope change. Report the blocker and do not silently choose a new architecture.
