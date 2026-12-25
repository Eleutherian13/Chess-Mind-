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
