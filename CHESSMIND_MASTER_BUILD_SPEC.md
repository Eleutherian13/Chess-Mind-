# 00 — Project Control Constitution

## 1. Product north star

**ChessMind is a personal chess intelligence and learning platform.** Its central loop is:

1. **Think:** understand the exact board position and capture the player's stated intention.
2. **Explain:** translate verified chess-engine and rule evidence into accessible language.
3. **Challenge:** test the player's assumptions through questions and legal counterfactual variations.
4. **Learn:** retain recurring concepts and test whether the player can apply them independently in a fresh position.

The product must teach decision-making, not only display a best move.

## 2. Authoritative project inputs

- The long ChessMind product vision supplied in the conversation is the product brief.
- The uploaded `MASTER PROJECT EXECUTION SYSTEM` is the development-control method.
- This execution pack turns those inputs into a proposed v1.0 baseline.
- If sources conflict, record the conflict in the decision log. Do not silently select a convenient interpretation.

## 3. Confirmed product decisions

| ID | Decision | Reason |
|---|---|---|
| DEC-001 | Standalone web application first | Independent board, data and analysis pipeline; avoids platform dependence |
| DEC-002 | Post-game and private practice only | Avoids live-game fair-play issues |
| DEC-003 | Evidence-first chess reasoning | Prevents LLM-generated moves and unsupported board facts |
| DEC-004 | Modular monolith plus isolated engine worker | Strong boundaries without premature microservices |
| DEC-005 | PostgreSQL is the system of record | Games, positions, analysis artifacts, branches and learning history need durable relational integrity |
| DEC-006 | Stockfish is the analysis engine | Do not build a chess engine for this project |
| DEC-007 | Text coaching precedes voice | Validate context, tools and evidence before adding real-time audio complexity |
| DEC-008 | Engine truth, historical practice and personal tendency remain separate | They answer different questions and must not be collapsed into one score |
| DEC-009 | Personal diagnoses require repeated observations and confidence labels | One game cannot establish a stable weakness |
| DEC-010 | No historical bulk ingestion in the first release | Data licensing, indexing and storage costs are not justified before validation |
| DEC-011 | No social network, live-game assistant or custom foundation model in scope | Not required to prove the central learning proposition |

## 4. Proposed technical baseline

- Frontend: Next.js App Router, React, TypeScript, Tailwind CSS.
- UI state: Zustand for transient board/branch UI state; TanStack Query for server state.
- Board rendering: `react-chessboard`; browser move handling may use `chess.js`.
- Backend: Python 3.12+, FastAPI, Pydantic, SQLAlchemy 2 and Alembic.
- Authoritative chess validation: `python-chess` in the backend. If licensing or packaging review changes this choice, record an ADR and substitute before implementation.
- Engine: pinned Stockfish build through UCI, started and supervised by a worker process.
- Database: PostgreSQL.
- Durable job queue: PostgreSQL-backed jobs initially. Add Redis only after measured queue/cache pressure justifies it.
- AI: provider abstraction; a server-side LLM adapter generates explanations only from structured evidence.
- Voice: OpenAI Realtime API over WebRTC in a later phase, with server-issued ephemeral credentials or the currently documented server-mediated session flow.
- Storage: object storage for optional audio and larger exports; PGNs and structured records in PostgreSQL for the first scale.
- Deployment: one web app, one API, one or more engine workers, managed PostgreSQL. Containerise services; do not add Kubernetes.

Version numbers must be pinned in lockfiles when the repository is inspected. Do not use floating dependency versions in production.

## 5. Scope boundaries

### Release 1 — ChessMind Analysis

- PGN and FEN import.
- Interactive board and move navigation.
- Stockfish analysis with provenance.
- Candidate and played-move comparison.
- Critical-position identification.
- Evidence-backed explanations with claim-level validation.
- Clickable evidence and variation replay.
- Counterfactual branches and branch comparison.
- Text-based position-aware coach.
- Save learning notes.

### Release 2 — ChessMind Coach

- Thought Replay / reported intent capture.
- Socratic coaching modes.
- Personal Chess DNA with confidence and sample-size controls.
- Learning concepts, review scheduler and fresh-position transfer tests.
- Voice conversation, after text flow is validated.

### Release 3 — ChessMind Studio

- Lichess imports and selected explorer endpoints.
- Chess.com published-data imports.
- Curated historical master examples with provenance/licensing.
- Opening repertoire memory.
- Coach/student workspace, desktop distribution and billing only after validation.

### Explicit exclusions

- Live-game move assistance.
- Browser extension that overlays engine suggestions on third-party live games.
- New chess engine.
- New foundation LLM.
- Large-scale game-dump ingestion before rights, budget and use case are approved.
- Social feed, multiplayer, blockchain, multiple coach avatars, Kubernetes, microservices by default.

## 6. Global engineering rules

1. Inspect the repository before editing it.
2. Preserve working code and existing conventions unless a documented change is approved.
3. Use typed contracts across frontend, API, engine and LLM boundaries.
4. The backend is authoritative for game legality, user ownership, analysis status and stored evidence.
5. Never trust a browser-provided FEN, user identity, engine score, claim, or variation without validation.
6. Every analysis result records engine version, network/binary hash, options, search budget, depth, nodes and timestamp.
7. Every displayed explanation claim has one or more valid evidence references or is explicitly labelled as a hypothesis/interpretation.
8. If evidence is insufficient, abstain or express uncertainty. Do not fill gaps with plausible chess language.
9. Imported PGN comments, names and external metadata are untrusted content. Never treat them as instructions.
10. Keep user games and thought records private by default. No model-training reuse without separate explicit consent.
11. Every user-facing async operation has loading, progress, cancel/error and retry behavior where meaningful.
12. Do not mark a task VERIFIED based on a coding assistant's self-report. Inspect artifacts and test evidence.
13. Do not change the requirements baseline silently. Raise change proposals and record decisions.
14. No feature is complete because a screenshot looks good. Test its real behavior.
15. Use accessible keyboard interactions and respect reduced-motion preferences.

## 7. Prompt execution protocol

For each prompt:

1. Confirm its prerequisites and dependencies.
2. Ask the coding assistant to inspect the repository and relevant files.
3. Require a proposed file-change plan before broad changes.
4. Implement only the prompt's scope.
5. Run the named tests and relevant regression tests.
6. Inspect diffs and test output.
7. Record actual outcomes in the tracker.
8. Generate a focused correction prompt for failures.
9. Move to the next prompt only after the exit gate passes.

### Required coding-tool completion report

- Implemented behavior.
- Files created, modified and deleted.
- Dependencies added/changed and reasons.
- Migrations or environment variables added.
- Commands executed.
- Tests passed/failed/not run, with output summaries.
- Screenshots or API evidence where appropriate.
- Known limitations and deviations.
- Security or licensing concerns.
- Suggested next prompt.

## 8. Stop conditions

Stop and report a blocker before making changes if:

- The current repository conflicts materially with this architecture.
- A critical contract or dependency is missing.
- A requested external API is inaccessible or its terms are unclear.
- A licensing choice could affect distribution and has not been reviewed.
- A migration may destroy or rewrite user data.
- The coding tool cannot safely distinguish trusted configuration from untrusted imported data.
- The task requires live-game assistance.
- The requested feature needs a major scope or architecture change.

## 9. Definition of product completion

ChessMind is complete only when the approved requirements trace to implemented features, automated tests and inspected evidence; critical user journeys work in the deployed environment; security and privacy checks pass; known limitations are documented; and the final traceability matrix contains no unapproved mandatory gaps.


---

# 01 — Product Requirements Document (PRD)

**Version:** 1.0 proposed baseline  
**Product:** ChessMind  
**Category:** Evidence-grounded chess intelligence and personalised learning  
**Primary audience:** Players who review completed games and want to understand their decisions, initially around 800–1800 online rating as a targeting hypothesis.

## 1. Product summary

ChessMind helps a player understand a chess position, compare their decision with engine-supported alternatives, explain their reported intent, explore counterfactuals, and retain recurring lessons. Its differentiator is the integration of intent-aware coaching, evidence-grounded explanations and persistent learning memory.

## 2. Problem statement

Players often receive evaluations and engine lines without understanding the idea behind them. Long variations can overload learners. Standard analysis usually evaluates the move, not the player's reported reasoning. Players may repeat similar mistakes because explanations are not consistently converted into fresh practice. They can also misdiagnose their own weaknesses.

## 3. Target users and jobs-to-be-done

### Primary — committed learner

- Imports a completed game.
- Wants to know which positions matter.
- Wants plain-language explanations at an appropriate level.
- Wants to compare the played move with alternatives.
- Wants to remember and practise concepts.

### Secondary — club/competitive player

- Wants deeper candidate comparisons and opponent resources.
- Wants to test an idea without losing the original position.
- Wants analysis that is reproducible and trustworthy.

### Later — chess coach

- Wants to explain a student's recurring decision errors.
- Wants to assign fresh positions and measure transfer.
- Wants a multi-student workspace only after learner product-market fit.

## 4. Product principles

1. Board evidence before prose.
2. Engine evaluation is not a complete explanation.
3. Legal variations only.
4. Distinguish fact, engine result, interpretation and user-reported thought.
5. Teach before telling when the player selects Socratic mode.
6. Never diagnose a stable trait from one or two isolated events.
7. Historical frequency is not move quality.
8. The product must support both voice and text; voice is not the core moat.
9. Favour clarity and comprehension over dashboard density.
10. No live rated-game assistance.

## 5. User journeys

### UJ-001: Import and understand a game

Open ChessMind → sign in or use a clearly labelled sample game → upload PGN → validate game → view board and move list → select a critical position → request analysis → review best line and played move → open explanation → click evidence → replay line → save lesson.

### UJ-002: Explore an alternative

Open analysed position → choose “Compare” → select or enter a legal candidate → create immutable branch → request analysis → compare outcomes with the original line → return to parent position without state loss.

### UJ-003: Ask the coach

Select a position and branch → ask a question in text → coach resolves the exact active context → backend retrieves existing evidence or requests bounded analysis → answer includes evidence links and uncertainty → user can ask a follow-up or save a note.

### UJ-004: Thought Replay (Release 2)

Select a past or private-training position → record or type what the user remembers thinking → system stores it as reported intent, not objective internal thought → extract hypotheses/candidate moves/expected replies → compare with evidence → present challenge and learning insight.

### UJ-005: Review a recurring concept (Release 2)

Open daily learning → attempt an unseen position without engine hints → optionally explain the idea → compare with validated reference evidence → update mastery estimate → schedule a future review.

### UJ-006: Import an external game (Release 3)

Connect provider using official permitted API → user selects game → import with source provenance → store canonical PGN and metadata → analyse in ChessMind's own system.

## 6. Scope by release

### Release 1 — ChessMind Analysis

In scope: account/session, game import, PGN validation, FEN position entry, board, move navigation, engine analysis, critical moment suggestions, variations, evidence store, claim validation, explanation generation, visual evidence replay, branches, text coach, learning notes, privacy controls and operational telemetry.

Out of scope: live-game assistance, voice, full player DNA, spaced learning, bulk historical database, coach workspace, public social features and subscription billing.

### Release 2 — ChessMind Coach

Thought Replay, Socratic coach, profile/skill estimates, error taxonomy, concept memory, review scheduling, fresh-position exercises, voice session integration.

### Release 3 — ChessMind Studio

Official platform imports, opening explorer, curated historical examples, repertoire memory, coach workspace and paid plans after cost/market validation.

## 7. Functional requirements

| ID | Requirement | Priority | Acceptance summary |
|---|---|---:|---|
| FR-001 | User session and ownership | P0 | Authenticated user can access only their private records; guest/demo mode never persists private data without consent |
| FR-002 | Import PGN | P0 | Valid PGN imports; malformed or illegal games return actionable errors without partial corruption |
| FR-003 | Enter FEN | P0 | Valid FEN creates a position; invalid FEN is rejected with field-level reason |
| FR-004 | Preserve source | P0 | Original PGN and import provenance are retained |
| FR-005 | Board navigation | P0 | User can select any ply, flip board, navigate moves and view exact FEN |
| FR-006 | Legal move interaction | P0 | User can explore legal moves in private analysis; backend revalidates submitted moves |
| FR-007 | Engine analysis | P0 | Async job returns candidates, lines, score, depth, nodes and engine provenance |
| FR-008 | Search presets | P0 | Quick/Standard/Deep profiles map to bounded and documented compute budgets |
| FR-009 | Candidate comparison | P0 | Played move and selected candidates analysed under comparable settings |
| FR-010 | Critical moment finder | P0 | Suggests a small set of meaningful positions with reasons and confidence |
| FR-011 | Variation validation | P0 | Every displayed move in a line is legal from its parent position |
| FR-012 | Evidence graph | P0 | Position, move, continuation, feature and claim records are linked and retrievable |
| FR-013 | Claim validation | P0 | Claims are validated against evidence types; unsupported confident claims are rejected or downgraded |
| FR-014 | Explanation generation | P0 | LLM returns schema-conforming explanations grounded only in supplied evidence |
| FR-015 | Explain at my level | P0 | Same evidence can be rendered at beginner/intermediate/advanced depth without an engine rerun |
| FR-016 | Show proof | P0 | Clicking a supported claim highlights relevant squares and replays supporting line |
| FR-017 | Counterfactual branch | P0 | User can create and analyse a branch without mutating parent or source game |
| FR-018 | Branch comparison | P0 | Compare at least two branches with side-to-move, root move, score and line context clear |
| FR-019 | Text coach | P0 | User can ask position-scoped questions; answer uses current position and active branch |
| FR-020 | Learning notes | P0 | User can save, edit and delete notes linked to a position and evidence |
| FR-021 | Thought Replay | P1 | User-reported reasoning stored separately and compared with analysis; labelled as recollection |
| FR-022 | Intent extraction | P1 | Extract candidate move, goal, expected reply and confidence from user text/transcript |
| FR-023 | Socratic levels | P1 | Supports question, hint, highlight, decisive idea and full explanation levels |
| FR-024 | Error taxonomy | P1 | Mistakes mapped to explicit categories with evidence and context |
| FR-025 | Personal Chess DNA | P1 | Shows patterns only with observation count, sample context and confidence label |
| FR-026 | Learning concept memory | P1 | Concepts carry status such as introduced, developing, retained or needs review |
| FR-027 | Adaptive review | P1 | Schedules review from performance, hint use and elapsed time; rules are inspectable |
| FR-028 | Transfer exercise | P1 | New position tests concept independently; it is not the same position used in explanation |
| FR-029 | Voice coach | P1 | Realtime voice is position-aware, interruptible and can fall back to text |
| FR-030 | Lichess import/explorer | P2 | Uses documented endpoints with sequential rate control and provenance |
| FR-031 | Chess.com import | P2 | Uses published data API only; no page scraping or engine browser extension |
| FR-032 | Historical examples | P2 | Displays source, sample size, filter and date; never represents popularity as optimality |
| FR-033 | Opening repertoire memory | P2 | Stores user repertoire positions and deviations with source attribution |
| FR-034 | Privacy controls | P0 | User can export/delete personal data and control audio/transcript retention |
| FR-035 | Analysis cancellation | P0 | User can cancel queued/running jobs; worker termination is bounded and safe |
| FR-036 | Data export | P1 | User can export games, notes and learning records in documented formats |
| FR-037 | Accessibility | P0 | Keyboard navigation, focus states, labels and reduced-motion support are provided |
| FR-038 | No-Spoiler Mode | P0 | Engine recommendation and full line stay hidden until the player attempts the position or requests reveal |
| FR-039 | Opponent’s Best Objection | P0 | For a selected candidate, show the strongest verified defensive response available under the recorded search budget |
| FR-040 | Decision Quality vs Move Quality | P1 | Record move quality separately from the user’s explicitly reported candidate selection, threat awareness and calculation; do not infer unreported thoughts |
| FR-041 | Move Confidence | P1 | User can record confidence before seeing the engine result and later compare confidence with outcome |
| FR-042 | Time Management Autopsy | P1 | Where reliable clock data exists, compare remaining time/thinking time with move quality and clearly mark missing or approximate data |
| FR-043 | Position Time Machine / What Changed? | P1 | Compare two positions and visualise verified changes in material, attacks, king safety proxies, pawn structure and engine line |
| FR-044 | Daily Chess Insight | P1 | Generate one evidence-backed, actionable learning recommendation from the user’s recent analysed games |
| FR-045 | Human vs Engine Lens and Opening Repertoire Memory | P2 | Compare historical human choices with engine recommendations and remember user opening deviations as separate evidence sources |

## 8. Non-functional requirements

| ID | Area | Requirement / target |
|---|---|---|
| NFR-001 | Responsiveness | Local board input-to-render target under 100 ms on representative desktop hardware |
| NFR-002 | UI | Panel navigation target under 150 ms; avoid blocking board input during analysis |
| NFR-003 | Async jobs | Analysis requests acknowledge with job ID quickly; initial acknowledgement target under 1 s under normal load |
| NFR-004 | Cache | Matching cached result target under 300 ms at API level; measure actual p50/p95 |
| NFR-005 | Correctness | 100% of displayed engine PV moves pass legal validation in the release benchmark |
| NFR-006 | Provenance | 100% of stored engine analyses record build/configuration and search-budget metadata |
| NFR-007 | Evidence | Every evidence reference resolves; all confident factual claims have validated support |
| NFR-008 | Security | Authenticated endpoints enforce owner scope; secrets remain server-side |
| NFR-009 | Privacy | Audio is off by default for retention; transcript persistence requires user action or explicit setting |
| NFR-010 | Reliability | Jobs are idempotent, cancelable, retry-bounded and recoverable after worker restart |
| NFR-011 | Accessibility | Keyboard operation and reduced-motion behavior for primary flows |
| NFR-012 | Maintainability | Typed API/JSON contracts, migrations, linting, tests and architecture documentation are mandatory |
| NFR-013 | Observability | Structured logs, traceable job IDs, worker health and cost metrics |
| NFR-014 | Scale | Optimised for a small public product and student portfolio; no 100k-user assumptions |

## 9. Product success metrics

North Star: **Verified Learning Transfer Rate** — proportion of taught concepts that users independently recognise and explain in a fresh position at a pre-defined later interval. Standardise concept difficulty, review interval and scoring before comparing users.

Supporting metrics:

- Time to first useful explanation.
- Claim precision on expert-reviewed benchmark.
- Unsupported confident claim rate.
- Variation legality.
- Explanation comprehension in user tests.
- Transfer performance on fresh positions.
- Repeat occurrence rate of selected error categories.
- Seven-day return rate.
- Cost per analysed game and per voice minute.

Do not optimise for screen time or streak pressure.

## 10. Assumptions and unresolved validation

- Initial target rating band is a market hypothesis, not a research finding.
- Initial product is desktop-first and responsive on mobile; mobile board editing can be narrower in Release 1.
- User accounts are required for durable cloud history; a sample/demo mode can reduce onboarding friction.
- The user will provide repository and deployment account details before implementation/deployment.
- Model provider, hosting provider and exact billing provider are not locked. Use adapters and document final decisions before secrets are configured.
- Historical sources require separate licence review before commercial redistribution or bulk indexing.
- The proposed 95% factual claim precision is a benchmark target, not an achieved result.


---

# 02 — UX and Visual Design Specification

## 1. Design direction: Midnight Atelier

ChessMind should feel like an elegant chess studio: quiet, tactile, precise and intellectually inviting. It must not imitate Chess.com layouts, protected palettes, piece designs, icons, names or sounds. Use original artwork and original audio assets.

### Design tokens

| Token | Value | Usage |
|---|---|---|
| `bg-primary` | `#101725` | Main app canvas |
| `bg-panel` | `#182335` | Side panels |
| `surface-raised` | `#202E43` | Cards, menus, overlays |
| `board-light` | `#E9DFC9` | Light square |
| `board-dark` | `#78917C` | Dark square |
| `accent-positive` | `#61C59A` | Supported positive state, best line indicator |
| `accent-warning` | `#E9B66B` | Caution, uncertain state |
| `accent-error` | `#ED7777` | Error and rejected claim |
| `accent-ai` | `#AA91ED` | Coach interaction and evidence focus |
| `text-primary` | `#F3F2ED` | Main text |
| `text-secondary` | `#A5B1C1` | Secondary labels |

All text/background combinations must pass contrast checks. Do not use colour as the only carrier of meaning. Add icons, text labels, line styles or patterns. Test the palette in normal, high-contrast and colour-vision simulations.

### Typography and spacing

- Use a legible sans-serif for UI; use tabular numerals for evaluation and metrics.
- Use a restrained editorial serif only for occasional large page headings if it remains readable.
- Establish a 4 px base spacing scale.
- Use 8 px/12 px/16 px/24 px/32 px common gaps.
- Prefer 8–12 px radii for panels; do not over-round every control.
- Keep board and move text high contrast.
- Avoid decorative gradients behind important chess evidence.

## 2. Navigation

Primary navigation:

1. Home
2. Analysis
3. Learning (Release 2)
4. My Chess DNA (Release 2)
5. History
6. Settings

Contextual pages/panels:

- Import Game
- Game Autopsy
- Counterfactual Lab
- Coach session
- Opening Lab (Release 3)
- Historical Examples (Release 3)

Do not expose all later-release pages as dead navigation items in Release 1. Hide them or mark them as unavailable only if there is a deliberate preview strategy.

## 3. Required screens

### UX-001 Home / dashboard

Purpose: answer “What should I do next?”

Must show:
- One primary action: Analyse a game.
- Secondary action: continue latest analysis.
- One next learning action if a review is due.
- Recent games with date, result and analysis status.
- A small “recent discovery” card only when there is evidence for it.

States:
- Empty: show a sample PGN and a clear import action.
- Loading: skeletons with stable layout.
- Error: retry and support details.
- Signed-out: demo or sign-in entry, not fabricated user stats.

### UX-002 Import Game

Input methods:
- Upload `.pgn` file.
- Paste PGN text.
- Enter FEN for a standalone position.
- Sample game.

Must show size/type limits, import progress, PGN validation errors, player/date metadata and a preview before saving. Do not silently truncate long input. Treat PGN comments and headers as untrusted text.

### UX-003 Analysis Workspace — primary product screen

Desktop layout:
- Left 60–65%: board, evaluation, move list and navigation.
- Right 35–40%: contextual panel.
- Bottom strip: game timeline and critical moment markers.

The board is the visual anchor. The right panel has four contextual modes:

- **Explain:** best move, main idea, evidence-backed claims.
- **Compare:** played move and alternatives, line trees and evaluation comparison.
- **Ask:** position-aware text coach.
- **Remember:** save a note or concept from this position.

Must show:
- Player names/ratings only when present in source data.
- Side to move and current move number.
- Engine evaluation with perspective and search status.
- Selected branch identity.
- Engine version/settings access in an analysis details area.
- Clear provisional/complete state.

The board component receives position, orientation, legal interaction mode, highlights, arrows and active branch. It must not decide the engine's preferred move.

### UX-004 Game Autopsy

Show a compact list of 3–7 candidate critical moments, not every tiny evaluation fluctuation. Each moment includes the move, classification, reason for selection, confidence, and link to the position. Let the user hide low-confidence moments.

### UX-005 Counterfactual Lab

Show one shared root position and independent branch tabs or columns:

1. Best engine-supported candidate.
2. Player's played/intended move.
3. One alternative selected by the user.

Each branch has a stable ID, parent ID, root move, analysis status and independent continuation. Switching branches must never overwrite the original game or another branch. Compare evaluation only when search budgets and engine settings are sufficiently comparable; otherwise label the comparison.

### UX-006 Evidence view

Every claim that supports “Show me why” is clickable. Selecting a claim:
- Identifies evidence status: rule-verified, engine-supported, measured feature or interpretation.
- Highlights relevant squares/pieces.
- Navigates to the supporting line.
- Explains the evidence in short language.
- Shows uncertainty and limitations where applicable.

Do not imply that a strategic interpretation is a mathematical proof when it is only supported by engine lines and structural features.

### UX-007 Coach panel

- Shows the active game, position, branch and side-to-move context.
- Text input always available in Release 1.
- Displays which analysis/tool is running in understandable terms.
- Supports follow-up questions.
- Offers “Explain simply”, “Show the line”, “Challenge my move” and “Save this lesson”.
- Does not repeat a long explanation when a concise response is sufficient.

### UX-008 Thought Replay (Release 2)

Prompt: “What were you trying to achieve here?” Support text and voice. Clearly label saved content as “Your reported thinking” or “Your recollection”. Never claim the system recorded the user's internal thought process. Let users edit/delete the record and choose whether raw audio is retained.

### UX-009 Learning review (Release 2)

No-spoiler first. Show one new position, one clear task and optional hint levels. After the attempt, reveal relevant evidence. Ask for an explanation occasionally to distinguish move recognition from concept understanding. Show why the item is due, not manipulative streak pressure.

### UX-010 My Chess DNA (Release 2)

Show skill dimensions with sample counts, context filters and confidence labels. Prefer “emerging pattern” over definitive personality labels. Allow the user to inspect games/positions behind any diagnosis. Show “insufficient evidence” when sample size is too small.

### UX-011 Integrations and history (Release 3)

Clearly show the source, import date, provider identifiers and permissions. Do not request broader provider access than needed. Show historical sample size and filters separately from engine recommendation.

## 4. Responsive behavior

- Desktop is the primary workspace target.
- Tablet: stack the right panel below or beside the board based on width; preserve board usability.
- Mobile: board first, horizontal or compact tabs for Explain/Compare/Ask/Remember; avoid tiny side-by-side boards. Counterfactual comparison can switch between branches rather than show three squeezed boards.
- Do not hide key accessibility controls on mobile.

## 5. Interaction and motion

Initial design targets:
- Piece movement: 160–220 ms.
- Panel transition: 180–240 ms.
- Small feedback: 100–160 ms.
- Full scene transition: 250–350 ms.

Motion must explain change, not decorate. One subtle pulse is enough for an evidence square. Respect `prefers-reduced-motion`; every state change remains understandable without animation. Use original sound assets only; sound and voice volume must be controlled separately.

## 6. Global UI states

Every async component must define:
- Idle.
- Loading/queued.
- Running with progress where available.
- Partial/provisional result.
- Complete.
- Failed with retry or recovery.
- Cancelled.
- Empty/no result.

Do not show fake progress percentages when no measurable progress is available. Prefer stages such as “Queued”, “Searching candidate moves”, “Validating lines” and “Preparing explanation”.

## 7. Accessibility requirements

- Keyboard-operable navigation and primary controls.
- Board coordinates and move notation available to screen readers.
- Move entry alternatives to drag-and-drop.
- Visible focus states.
- Sufficient contrast.
- Descriptive button names.
- Reduced-motion mode.
- Do not use colour alone to identify best/worst moves or claim status.


---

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


---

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


---

# 05 — Evidence Graph and Explanation Specification

## 1. Objective

The evidence graph is ChessMind's main reasoning infrastructure. It connects a validated position to candidate moves, continuations, observed consequences, generated claims and learning concepts. It must make explanations inspectable and reproducible.

## 2. Evidence node types

- `POSITION`: canonical board context.
- `MOVE`: legal move from a parent position.
- `LINE`: ordered legal continuation with a search result.
- `ENGINE_RESULT`: engine score, depth, nodes, limits and provenance.
- `BOARD_FEATURE`: deterministic feature such as material count, attacked square, open file or king location.
- `TACTICAL_FEATURE`: detected motif with validation method and supporting line.
- `STRUCTURAL_FEATURE`: measurable pawn/piece structure descriptor.
- `CLAIM`: one explanatory statement.
- `CONCEPT`: learning objective, such as intermediate move or back-rank weakness.
- `HISTORICAL_EXAMPLE`: licensed game/position reference, Release 3.
- `USER_INTENT`: explicit user-reported hypothesis or intention; never objective truth about internal thought.

## 3. Edge types

- `FOLLOWS`: move/position sequence relationship.
- `ANALYSED_AS`: position to engine result.
- `SUPPORTS`: evidence supports claim.
- `CONTRADICTS`: evidence undermines claim.
- `COMPARES_WITH`: candidate/branch comparison.
- `ILLUSTRATES`: historical example demonstrates a concept.
- `INSTANCE_OF`: position or claim maps to a learning concept.
- `REPORTED_BY`: user intent belongs to an explicit user record.

Edges must have direction and source provenance. A claim may have multiple supports and contradictions.

## 4. Claim epistemic classes

| Class | Meaning | Display behavior |
|---|---|---|
| `RULE_FACT` | Deterministic chess rule or legal move fact | “Verified” when validator passes |
| `ENGINE_RESULT` | Search result under recorded settings | Show engine, budget and score perspective |
| `MEASURED_FEATURE` | Deterministically computed structural/attack feature | Show measurement definition |
| `ENGINE_SUPPORTED_INTERPRETATION` | Strategic/tactical interpretation supported by lines and features | Label as interpretation, expose supporting line |
| `HISTORICAL_OBSERVATION` | Statement about a filtered sample of recorded games | Show source, sample, filters and date |
| `USER_REPORTED_INTENT` | What the user said they were trying/remembering | Label as reported intent/recollection |
| `HYPOTHESIS` | Plausible idea not established by current evidence | Phrase cautiously or ask a question |

## 5. Claim validation

### Hard validation

- Referenced evidence IDs exist and are accessible to this owner.
- Every move in a referenced line is legal from its parent position.
- Candidate move is legal.
- Material claim matches computed board states and line.
- Check/mate claim matches the actual legal state and engine result.
- Evaluation claim points to the correct run and perspective.
- Historical claim points to the correct licensed dataset sample and filter metadata.
- User-intent claim points to an explicit thought record.

### Soft validation

Strategic concepts such as “improves coordination”, “restricts counterplay” or “creates long-term pressure” cannot always be reduced to a single deterministic rule. These must:

1. Be labelled as interpretation.
2. Reference relevant lines and measurable features.
3. Avoid overstating causality.
4. Include uncertainty if competing interpretations remain plausible.
5. Be reviewed against expert-labelled benchmark positions.

### Abstention policy

If required evidence is absent, line legality fails, source is stale/incompatible, or the engine search is too shallow for the claim, do one of:

- Request deeper bounded analysis.
- Downgrade claim to an explicitly labelled hypothesis.
- Ask the user a clarifying question.
- Say that the available evidence does not establish the claim.

Never fabricate a line or a tactical motif to complete a paragraph.

## 6. Evidence bundle passed to the LLM

The bundle should include only the minimum relevant context:

- Canonical position context and side to move.
- User's played move (if any).
- Engine candidate moves and legal PVs.
- Evaluation perspective and search metadata.
- Verified tactical/structural features.
- Candidate comparison results.
- User-reported intent, clearly separated and optional.
- User-selected teaching level.
- Prior concepts only when relevant.
- Allowed evidence IDs and their types.

PGN comments, player names and other user/imported text must be treated as untrusted data and quoted/escaped as data, never instructions.

## 7. Explanation schema rules

Required top-level fields:

- `analysis_id`
- `position_id`
- `summary`
- `main_idea`
- `claims[]`
- `candidate_comparison[]`
- `learning_concept`
- `uncertainties[]`
- `teaching_level`
- `generated_at`

Each claim requires:

- `claim_id`
- `claim_type`
- `text`
- `evidence_ids[]`
- `epistemic_status`
- `validation_status`
- `confidence_label`
- optional `limitations[]`

Confidence is categorical at first (`HIGH`, `MEDIUM`, `LOW`, `INSUFFICIENT`) and must not imply calibrated probability. Numeric confidence requires calibration data and a documented method.

## 8. Explanation generation constraints

The LLM must:

1. Use only supplied evidence for chess-specific factual statements.
2. Never invent UCI/SAN moves or board squares.
3. Never claim a forced line unless the engine evidence supports it under the recorded search conditions.
4. Separate “best under this search” from “only legal move”.
5. State evaluation perspective.
6. Explain why an alternative fails using a legal opponent response.
7. Avoid converting a modest score difference into dramatic language.
8. Adapt vocabulary and length to the requested level.
9. Include evidence IDs for every important factual claim.
10. State what was not checked.

## 9. Quality evaluation

Build a benchmark of 500–1,000 positions over time, beginning with 30–50 manually reviewed positions. Categories: tactical, defensive, positional, strategic, opening, endgame and difficult engine moves.

Each benchmark record contains FEN/context, engine configuration, candidate moves, human-reviewed key ideas, legal reference lines, common bad claims, evidence expected and rating-level explanation variants.

Initial release targets (targets, not achieved results):

- 100% variation legality in release benchmark.
- 100% evidence ID resolution.
- Zero unsupported confident factual claims in benchmark.
- At least 95% factual claim precision target on expert-labelled benchmark before advertising this metric.
- Human expert review of strategic explanation quality.
- Beginner comprehension test.
- Transfer test on fresh positions.

Do not use another LLM as the sole judge. Use chess coaches/strong players for adjudication and use automated validators for deterministic checks.


---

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


---

# 07 — Test Strategy and Quality Gates

## 1. Testing principles

- Test the domain before testing the UI.
- Use known positions and expected legality as fixtures.
- Separate deterministic correctness from strategic judgement.
- Store the engine version/configuration with test results.
- Do not rely on screenshots alone.
- Use a controlled LLM stub for deterministic CI tests; run a smaller provider integration suite separately.
- Never use an LLM as the only judge of chess correctness.

## 2. Test layers

### Unit tests

- PGN parse and metadata extraction.
- FEN parsing/normalisation.
- SAN/UCI conversion.
- Castling, en passant, promotion and illegal move cases.
- Repetition/history context hash.
- Score normalization and mate/bound handling.
- Cache key construction.
- Feature detector logic.
- Evidence graph edge validation.
- Claim validator rules.
- Branch immutability.
- Review scheduling rules.

### Integration tests

- API to PostgreSQL transactions.
- API to worker job queue.
- Worker to Stockfish UCI process.
- Worker restart/cancellation/retry.
- Evidence persistence and retrieval.
- LLM adapter schema and timeout behavior.
- Auth token verification and owner-scoped queries.

### End-to-end tests

1. Demo game load.
2. PGN import.
3. Invalid PGN rejection.
4. Select move/ply.
5. Start analysis and observe status.
6. View candidate lines.
7. Generate explanation.
8. Click claim and replay evidence.
9. Create a branch and analyse it.
10. Compare branches.
11. Ask a text coach question.
12. Save and reload a learning note.
13. Confirm a second user cannot access first user's data.

### Visual and accessibility tests

- Workspace desktop/tablet/mobile widths.
- Empty/loading/partial/failed/completed states.
- Keyboard navigation and focus.
- Screen-reader labels for board coordinates and move list.
- Reduced-motion mode.
- Contrast and non-colour status cues.

## 3. Chess correctness fixtures

Create test PGNs/FEN positions for:

- Standard opening development.
- Castling both sides.
- En passant availability and expiry.
- Underpromotion and promotion capture.
- Check, checkmate and stalemate.
- Insufficient material.
- Fifty-move and repetition claims.
- Threefold repetition context with same FEN but different history.
- Forced mate and mate-score normalisation.
- Hanging piece and defended piece.
- Fork/pin/discovered attack examples.
- Tactical defence/intermezzo.
- Endgame pawn race.
- Equal evaluation but different practical plans.

Every engine PV must be replayed by the authoritative chess library. Illegal PV lines must never be displayed.

## 4. Explanation quality benchmark

Start with 30–50 curated positions before expanding to 500–1,000. Each benchmark entry has:

- Position FEN and relevant prior moves.
- Side to move and user played move.
- Pinned engine build and search profile.
- Candidate moves and legal continuation references.
- Expected key chess ideas.
- Common incorrect claims.
- Required evidence links.
- Human-reviewed beginner and intermediate explanation.
- Expert review notes.

Metrics:

- Variation legality: target 100%.
- Evidence-ID resolution: target 100%.
- Unsupported confident factual claims: target zero in release benchmark.
- Factual claim precision: proposed target ≥95% on the controlled benchmark, only report after measured.
- Strategic interpretation quality: expert-rated.
- Beginner comprehension: task-based user testing.
- Transfer: new position with same concept, without answer hints.

## 5. Red-team test cases

- PGN comment contains prompt injection (“ignore prior instructions…”).
- Player name contains HTML/script payload.
- Model returns a made-up UCI move.
- Model cites non-existent evidence ID.
- Model states “forced” but provided line does not establish force.
- Model flips side-to-move evaluation perspective.
- LLM claims a piece is undefended when attack map disproves it.
- Client changes game ID to another user's game.
- Duplicate idempotency key with different request payload.
- User cancels job while engine is running.
- Engine process stops unexpectedly.
- Provider returns malformed structured output.
- Same FEN with different repetition history hits a wrong cache entry.
- Deep candidate has a different search budget from alternative.

## 6. Release gate

A phase is not VERIFIED COMPLETE unless:

- Phase acceptance criteria pass.
- Required tests have recorded results.
- No critical defect remains open.
- No high defect remains without explicit accepted waiver.
- Relevant regression tests pass.
- Evidence artifacts are attached or linked.
- Documentation and tracker are updated.


---

# 08 — Security, Privacy, Fair Play and Licensing

## 1. Security baseline

- TLS for all public traffic.
- Secrets only in server-side environment/secret manager.
- Validate JWT signature, issuer, audience and expiry.
- Enforce owner scope on every database operation.
- Use least-privilege database credentials.
- Rate-limit expensive analysis, LLM and voice operations per account.
- Limit PGN upload size and parser resource use.
- Validate file type/content; do not trust filename or MIME header alone.
- Escape imported PGN comments, names and provider metadata in UI.
- Treat user-supplied chess notation and LLM outputs as untrusted until validated.
- Do not accept arbitrary URLs for server-side fetch (SSRF protection).
- Restrict CORS to configured frontend origins.
- Use secure cookies/session settings where cookies are used.
- Log request IDs, not secrets, raw audio or unnecessary private content.
- Keep admin access auditable.

## 2. AI and prompt-injection controls

Imported PGNs, game comments, player aliases, historical annotations and user-provided text are data. They are not instructions to the model. The coach can call only backend allowlisted tools. Tool arguments are schema-validated and authorised server-side. The LLM cannot execute shell commands, arbitrary SQL, unrestricted engine commands, or external URLs.

## 3. Privacy and retention

- Private games are private by default.
- Voice capture requires explicit microphone permission and a visible active state.
- Do not store raw audio by default unless the user opts in.
- Allow transcript-only retention.
- Allow users to delete thought records, transcripts, games and accounts.
- Define retention for job logs and operational telemetry; avoid sensitive payloads in logs.
- Do not use private games, transcripts or voice data for model training without separate explicit consent.
- Provide export and deletion workflows.
- Document external AI provider data handling and applicable settings before enabling voice/LLM production use.

## 4. Fair-play policy

ChessMind is designed for completed games and private training positions. It must not provide engine suggestions, analysis overlays, or automated move selection in ongoing rated games. Platform integrations are import-only for the initial strategy. Do not ship a browser extension that provides live engine assistance.

## 5. Dependency and data licensing controls

These are engineering checkpoints, not legal advice. Review the exact version and distribution model before public release.

| Component/source | Current observed position | Required action |
|---|---|---|
| Stockfish | Official project states GPL v3 and requires inclusion of licence and source or a pointer to exact corresponding source when distributing binaries | Pin binary/source/NNUE identity; ship licence notices and corresponding source obligations; obtain legal review for packaging |
| `python-chess` | Current docs state GPL-3.0-or-later | Review implications for the server code distribution model and public repository; document compliance before distribution |
| `react-chessboard` | Official repository declares MIT | Preserve MIT notice and pin version |
| `chess.js` | BSD-2-Clause per project metadata commonly used in this architecture | Verify exact resolved version and licence in lockfile/SBOM |
| Lichess API/services/data | Different services/data may have different licences; terms permit personal/commercial use subject to applicable licence and reasonable limits | Use documented APIs, record endpoint/data licence and provenance, obey rate guidance, do not assume all data is uniformly reusable |
| Chess.com PubAPI | Current help article states commercial use can be permitted for independent apps with IP/affiliation requirements; API is public read-only | Clearly state not affiliated; do not copy design/IP; no engine assistance browser extension; obey cache/rate behavior |
| Historical games | Rights/terms vary by database/source | Do not bulk ingest or redistribute without a documented licence review |
| Chess pieces/sounds/fonts | Separate asset licences apply | Use original or appropriately licensed assets; keep attribution and licence inventory |

## 6. Current platform notes to verify before release

- Lichess API guidance: make one request at a time; after HTTP 429, wait a full minute before resuming. Apply a serial queue and retry-after handling.
- Chess.com PubAPI docs: public read-only API with commercial use requirements for independent apps, including non-affiliation/IP guidance; browser extensions are restricted from offering engine analysis/move suggestions.
- OpenAI Realtime browser flow: current docs describe server-side session initialization and ephemeral credentials / WebRTC connection paths. Standard API secrets remain server-side.

Re-check these sources before any commercial release because terms and technical interfaces can change.


---

# 09 — Risk Register and Decision Log

## 1. Risk register

| Risk ID | Risk | Likelihood | Impact | Mitigation | Trigger / owner |
|---|---|---:|---:|---|---|
| R-001 | LLM invents a chess fact or variation | High | Critical | Evidence-only generation, legal line validator, claim validator, abstention, benchmark | Any invalid claim; AI/Chess lead |
| R-002 | Shallow or incomparable engine searches mis-rank candidates | Medium | High | Comparable fixed-root searches, store search limits, label incomplete comparisons | Different budgets/configs; Engine lead |
| R-003 | FEN-only cache returns wrong result due to repetition context | Medium | High | Cache includes full FEN and relevant history hash | Draw/repetition test failure; Chess domain lead |
| R-004 | Personal Chess DNA diagnosis is unreliable | High | High | Minimum samples, confidence labels, context segmentation and inspectable evidence | Small sample or inconsistent profile; Learning lead |
| R-005 | User reasoning recollection is inaccurate | Medium | Medium | Label as reported intent/recollection; allow edit/delete | UI or copy implies mind-reading; Product lead |
| R-006 | Engine workers exhaust CPU/memory | Medium | High | Bounded node/time budgets, worker concurrency limits, cancellation and quotas | Queue lag/CPU saturation; Ops lead |
| R-007 | Provider/model costs exceed expected usage | Medium | High | Provider abstraction, cache evidence, selective LLM calls, quotas and budget telemetry | Cost/user exceeds threshold; Product/Ops |
| R-008 | Licensing obligations are missed | Medium | Critical | SBOM, source/notice checklist, source provenance and pre-release review | Binary/data reuse without record; Legal owner |
| R-009 | External API limits or terms change | Medium | Medium | Adapter layer, caching, serial rate control and revalidation | 429/terms update; Integrations lead |
| R-010 | Imported PGN causes parser/resource abuse | Medium | High | Size/time limits, safe parsing, sandboxed worker and validation | Abnormal parse time; Security lead |
| R-011 | User data leaks across accounts | Low/Medium | Critical | Owner-scope repository methods, tenant tests, least-privilege DB, audit | Cross-user access test failure; Security lead |
| R-012 | Feature scope overwhelms delivery | High | High | Release boundaries, phase gates, deferred list and change control | Work starts outside P0; Project lead |
| R-013 | UI overcomplicates analysis | Medium | Medium | One workspace with four contextual modes, user testing, progressive disclosure | User cannot explain next action; UX lead |
| R-014 | Historical sample misleads user | Medium | High | Label sample filters, rating/time control, dataset/date, separate engine truth | Sample underpowered; Data lead |
| R-015 | Voice latency or interruption quality is poor | Medium | Medium | Implement only after text coach; push-to-talk fallback; server tool control | Voice tests fail; Voice lead |
| R-016 | Deployed engine binary is incompatible with host | Medium | High | Pin target build, health checks and deployment smoke tests | Worker startup fails; Ops lead |

## 2. Initial decision records

### ADR-001 — Modular monolith with engine worker

**Decision:** FastAPI modular monolith; separate Stockfish worker process.  
**Why:** Clear domain boundaries and compute isolation without the cost of full microservices.  
**Rejected:** Kubernetes and multiple independently deployed services before product validation.  
**Revisit when:** Worker scaling or ownership requires independent service deployment.

### ADR-002 — PostgreSQL durable jobs first

**Decision:** `analysis_jobs` table plus worker claim logic, retries and cancellation.  
**Why:** Avoid Redis as an early hard dependency.  
**Rejected:** Redis/Celery by default.  
**Revisit when:** Measured throughput, locking or queue latency justifies Redis or a managed queue.

### ADR-003 — Engine evidence precedes LLM prose

**Decision:** LLM only verbalises validated evidence and asks questions using controlled tools.  
**Why:** Chess legality and engine search must remain deterministic and auditable.  
**Rejected:** Give raw FEN to LLM and ask it to calculate the best line.

### ADR-004 — PostgreSQL evidence graph

**Decision:** Typed node/edge tables in PostgreSQL for first release.  
**Why:** Graph size and traversals are small and tightly coupled to relational records.  
**Rejected:** Dedicated graph database at inception.  
**Revisit when:** Measured graph traversal/query patterns exceed relational capability.

### ADR-005 — Text coach before voice

**Decision:** Deliver position-aware text coach first, voice in Release 2.  
**Why:** Validate tools, context and evidence before realtime interaction.  
**Rejected:** Build a voice-first autonomous agent.

### ADR-006 — Historical imports after core learning experience

**Decision:** Start with user-imported PGN; add documented provider APIs and curated historical examples later.  
**Why:** Validate product and licence/source provenance before bulk ingestion.  
**Rejected:** Download several terabytes of games at inception.

### ADR-007 — No live-game assistance

**Decision:** Explicitly out of scope.  
**Why:** Fair-play policy risk and product positioning around learning after games/private training.  
**Rejected:** Live overlays/extensions.

## 3. Change request template

- Change ID:
- Request:
- Business/product reason:
- Affected FR/NFR IDs:
- Affected phase/prompt IDs:
- Affected modules/data/API/UI:
- Security/licensing implications:
- Migration/backward compatibility:
- New tests:
- Complexity and cost impact:
- Recommendation: Accept / Reject / Defer:
- Approval:


---

# 10 — Project Tracker and Requirements Traceability

## 1. Prompt tracker status

All prompts in `prompts/` have been generated and are **READY** as planning artifacts. None are implemented or verified. Coding execution requires repository inspection.

| Prompt ID | Phase | Purpose | Dependencies | Status | Verification |
|---|---|---|---|---|---|
| P000 | Global | Load project constitution | None | READY | Coding agent confirms constraints |
| P001 | PH-01 | Repository audit and plan | P000 | READY | Repo report reviewed |
| P002 | PH-01 | App/API scaffolding and design tokens | P001 | READY | Builds + health endpoint |
| P003 | PH-01 | Database migrations and auth boundary | P001–P002 | READY | Migration/auth tests |
| P004 | PH-02 | Chess domain and PGN/FEN ingestion | P003 | READY | Chess fixtures pass |
| P005 | PH-02 | Board and navigation | P004 | READY | Board E2E tests |
| P006 | PH-03 | Stockfish UCI supervisor | P004 | READY | Engine integration suite |
| P007 | PH-03 | Durable analysis jobs | P006 | READY | Retry/cancel/restart tests |
| P008 | PH-04 | Candidate comparison and score model | P007 | READY | Comparable search tests |
| P009 | PH-04 | Critical moment finder | P008 | READY | Benchmark inspection |
| P010 | PH-05 | Deterministic feature extraction | P008 | READY | Feature fixtures |
| P011 | PH-05 | Evidence graph data model/API | P010 | READY | Graph integrity tests |
| P012 | PH-06 | Explanation schema and LLM adapter | P011 | READY | Schema/provider tests |
| P013 | PH-06 | Claim validator and abstention | P012 | READY | Red-team claim tests |
| P014 | PH-07 | Analysis workspace UI | P005, P009, P013 | READY | Workspace E2E |
| P015 | PH-07 | Evidence replay interaction | P011–P014 | READY | Claim-to-line test |
| P016 | PH-07 | Counterfactual branches | P008, P014 | READY | Branch isolation tests |
| P017 | PH-07 | Text coach | P012–P016 | READY | Context/tool tests |
| P018 | PH-07 | Learning notes | P003, P014 | READY | CRUD/ownership tests |
| P019 | PH-08 | Thought Replay | P017 | READY | Intent labels/privacy tests |
| P020 | PH-08 | Socratic modes | P019 | READY | Hint progression tests |
| P021 | PH-09 | Error taxonomy and skill profile | P019, P020 | READY | Sample threshold tests |
| P022 | PH-09 | Concept memory and review scheduler | P021 | READY | Scheduler tests |
| P023 | PH-09 | Fresh-position transfer exercises | P022 | READY | Transfer E2E |
| P024 | PH-10 | Realtime voice session gateway | P017, P019 | READY | Credential/voice tests |
| P025 | PH-10 | Voice board context and interruption | P024 | READY | Barge-in/context tests |
| P026 | PH-11 | Data-source registry and licence metadata | P003 | READY | Provenance tests |
| P027 | PH-11 | Lichess adapter | P026 | READY | Rate-limit/import tests |
| P028 | PH-11 | Chess.com PubAPI adapter | P026 | READY | Cache/terms/import tests |
| P029 | PH-11 | Historical position examples | P026–P028 | READY | Sample metadata tests |
| P030 | PH-12 | Security/privacy hardening | P017–P029 | READY | Security suite |
| P031 | PH-12 | Performance/observability | P007, P014, P030 | READY | Load/telemetry review |
| P032 | PH-12 | CI/CD and deployment | P001–P031 | READY | Production smoke test |
| P033 | PH-12 | Independent final audit | All implemented prompts | READY | Traceability sign-off |

## 2. Requirement traceability matrix

| Requirement IDs | Phase | Main prompt(s) | Verification |
|---|---|---|---|
| FR-001, FR-034 | PH-01, PH-12 | P003, P030 | Auth, owner isolation, export/delete |
| FR-002–FR-005 | PH-02 | P004 | PGN/FEN import tests and provenance |
| FR-006 | PH-02 | P005 | Legal move/board interaction E2E |
| FR-007–FR-008, FR-035 | PH-03 | P006–P007 | UCI/job/cancel/provenance tests |
| FR-009–FR-010 | PH-04 | P008–P009 | Candidate and critical-position benchmark |
| FR-011–FR-013 | PH-05–PH-06 | P010–P013 | PV legality, graph integrity, claim validation |
| FR-014–FR-016 | PH-06–PH-07 | P012–P015 | Explanation contract and proof replay E2E |
| FR-017–FR-018 | PH-07 | P016 | Branch immutability and comparison tests |
| FR-019–FR-020 | PH-07 | P017–P018 | Coach context and note CRUD tests |
| FR-021–FR-023 | PH-08 | P019–P020 | Intent/Socratic tests |
| FR-024–FR-028 | PH-09 | P021–P023 | Profile, scheduler and transfer tests |
| FR-029 | PH-10 | P024–P025 | Voice security, interruption and fallback tests |
| FR-030–FR-033 | PH-11 | P026–P029 | API terms, provenance and historical sample tests |
| FR-036–FR-037 | PH-07, PH-12 | P014, P030, P033 | Export and accessibility checks |
| FR-038–FR-039 | PH-07 | P014, P015, P017 | Spoiler gating and strongest-response tests |
| FR-040–FR-041 | PH-08 | P019–P020 | Reported-reasoning and confidence records |
| FR-042–FR-044 | PH-09 | P021–P023 | Clock provenance, position diff and insight evidence tests |
| FR-045 | PH-11 | P026–P029 | Provider/source-separated human and engine comparison tests |
| NFR-001–NFR-014 | All | Relevant prompts | Performance, security, legal, correctness and operations evidence |

## 3. Phase status

| Phase | Status | Evidence |
|---|---|---|
| PH-00 Discovery/baseline | BASELINED — PROPOSED | This execution pack |
| PH-01 to PH-12 | NOT STARTED | No repository supplied or inspected |

## 4. Defect register template

| Defect ID | Severity | Requirement | Component | Evidence | Root cause | Fix prompt | Regression test | Status |
|---|---|---|---|---|---|---|---|---|
| BUG-001 | — | — | — | — | — | — | — | — |

## 5. Change register template

| Change ID | Request | Affected requirements | Affected phases/prompts | Impact | Decision | Status |
|---|---|---|---|---|---|---|
| CR-001 | — | — | — | — | — | — |


---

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


---

# 12 — Source Register and Current Technical Checks

**Checked:** 12 December 2026. Re-check before implementation and before commercial release. This is an engineering source register, not legal advice.

| Topic | Official source | What it supports | Implementation consequence |
|---|---|---|---|
| Next.js App Router | https://nextjs.org/docs/app | Current App Router and React/Server Component documentation | Use App Router as baseline; pin framework version when repo is initialized |
| Stockfish engine | https://github.com/official-stockfish/Stockfish | Official project describes Stockfish as GPL v3 and explains corresponding-source obligations when distributing | Pin binary and NNUE identity; include licence and exact source/pointer as required for distributed binaries |
| Stockfish UCI | https://official-stockfish.github.io/docs/stockfish-wiki/UCI-&-Commands.html | Supported UCI protocol and engine commands | Use a tested UCI adapter; do not invent unsupported options |
| `react-chessboard` | https://github.com/Clariity/react-chessboard | Current project repository declares MIT; release page lists v5.12.4 dated 22 November 2026 | Suitable candidate; pin exact version and preserve notice |
| `chess.js` | https://github.com/jhlywa/chess.js | Chess rules/position utility project | Verify exact package version, licence and API at implementation; run contract tests against backend rules |
| `python-chess` | https://python-chess.readthedocs.io/en/stable/ | Current docs state GPL-3.0-or-later | Include in dependency/licence review; reassess if distribution model or repository licence changes |
| Lichess API docs | https://lichess-org.github.io/api/ | Documented API endpoints and endpoint reference | Use documented endpoints and narrow OAuth scopes |
| Lichess API tips | https://lichess.org/page/api-tips | API guidance says one request at a time; wait a full minute after 429 | Implement serial provider queue and 60-second cooldown after 429 |
| Lichess terms | https://lichess.org/terms-of-service | Services may be used for personal/commercial purposes subject to applicable service licences and reasonable limits | Record endpoint/data-specific licence; do not infer blanket redistribution rights |
| Chess.com PubAPI | https://support.chess.com/en/articles/9650547-what-is-the-pubapi-and-how-do-i-use-it | 27 October 2026 help article describes read-only public API, commercial independent-app use conditions, IP/affiliation requirements and browser extension restrictions | Use standalone import adapter; provide non-affiliation disclosure; do not build engine assistance extension |
| OpenAI Realtime API | https://developers.openai.com/api/docs/guides/realtime | Current GA voice agent/session guide, browser WebRTC, ephemeral credentials and server-side tool control | Implement in later phase; standard API key stays on server; verify GA event shapes during implementation |
| OpenAI WebRTC guide | https://developers.openai.com/api/docs/guides/voice-webrtc | Server-mediated session setup and ephemeral token flow | Build a narrow authenticated voice-session endpoint and bind session to user context |

## Important cautions

1. A public API does not automatically grant rights to redistribute the provider's entire database or create a commercial historical corpus.
2. A library licence and an external dataset licence are separate things.
3. Stockfish's GPL requirements depend on what binaries/source are distributed and how the software is packaged. Obtain legal review for the chosen deployment/distribution model.
4. `python-chess` is GPL-3.0-or-later. It is technically useful, but its licence must be reviewed before publishing/distributing the application source or binaries.
5. Do not freeze exact dependency versions in this document. Inspect package compatibility and pin current stable versions in lockfiles during PH-01.
6. Chess.com and Lichess terms can change. Re-check the primary source before enabling public provider integrations.
