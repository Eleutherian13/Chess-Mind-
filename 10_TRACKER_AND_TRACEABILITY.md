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
