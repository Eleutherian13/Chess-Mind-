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
