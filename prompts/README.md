# Copy-ready prompt library

Execute prompts in `10_TRACKER_AND_TRACEABILITY.md` order. Start with `P000`, then `P001`. Never execute all prompts in one request. Each prompt requires repository inspection, bounded scope, tests and a completion report. A prompt marked READY is not evidence that it has been run.

| ID | Prompt | Phase |
|---|---|---|
| P000 | Project-wide context and coding constitution | Global |
| P001 | Inspect the existing repository and produce a change plan | PH-01 |
| P002 | Establish application scaffolding and the design-token foundation | PH-01 |
| P003 | Create database migrations and the authentication/ownership boundary | PH-01 |
| P004 | Implement the chess domain and robust PGN/FEN ingestion | PH-02 |
| P005 | Build the interactive board, move list and position navigation | PH-02 |
| P006 | Implement the Stockfish UCI process supervisor | PH-03 |
| P007 | Implement durable asynchronous analysis jobs | PH-03 |
| P008 | Implement candidate and played-move comparison | PH-04 |
| P009 | Build the Critical Moment Finder | PH-04 |
| P010 | Implement deterministic chess feature extraction | PH-05 |
| P011 | Implement evidence graph persistence and query contracts | PH-05 |
| P012 | Create explanation schema and provider-neutral LLM adapter | PH-06 |
| P013 | Implement independent claim validation and abstention | PH-06 |
| P014 | Implement the Analysis Workspace | PH-07 |
| P015 | Implement claim-to-board evidence replay | PH-07 |
| P016 | Implement immutable counterfactual branches and comparison | PH-07 |
| P017 | Implement position-aware text coach and tool orchestration | PH-07 |
| P018 | Implement saved learning notes | PH-07 |
| P019 | Implement Thought Replay as reported intent capture | PH-08 |
| P020 | Implement Socratic coaching levels | PH-08 |
| P021 | Implement error taxonomy and confidence-aware player profile | PH-09 |
| P022 | Implement concept memory and adaptive review scheduling | PH-09 |
| P023 | Implement fresh-position transfer exercises | PH-09 |
| P024 | Implement secure Realtime voice session initialization | PH-10 |
| P025 | Integrate voice coach, board context and interruption | PH-10 |
| P026 | Create external data-source and licensing provenance registry | PH-11 |
| P027 | Implement Lichess import and opening-explorer adapter | PH-11 |
| P028 | Implement Chess.com published-data import adapter | PH-11 |
| P029 | Implement curated historical position retrieval | PH-11 |
| P030 | Perform security, privacy and dependency hardening | PH-12 |
| P031 | Add observability and measure performance/cost | PH-12 |
| P032 | Configure CI/CD and deploy the approved release | PH-12 |
| P033 | Conduct the independent final project audit | PH-12 |
