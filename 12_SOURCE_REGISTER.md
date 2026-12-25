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
