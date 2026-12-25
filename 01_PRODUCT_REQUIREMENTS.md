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
