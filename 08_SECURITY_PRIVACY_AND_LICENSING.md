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
