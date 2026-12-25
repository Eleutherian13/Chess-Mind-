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
