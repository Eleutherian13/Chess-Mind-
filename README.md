# ChessMind — Product & Engineering Execution Pack

**Baseline:** v1.0 (proposed for approval)  
**Prepared:** 12 December 2026  
**Product:** ChessMind — Understand the game. Understand your thinking.  
**Status:** Discovery complete from supplied product vision; requirements and architecture baselined for review; implementation not yet started.

## How to use this pack

This folder is the single source of truth for the first implementation cycle. Give your coding assistant the contents of `00_PROJECT_CONTROL.md` first. Then execute prompts in `prompts/` in the order shown in `10_TRACKER_AND_TRACEABILITY.md`. Do not run all prompts at once.

### Documents

| File | Purpose |
|---|---|
| `00_PROJECT_CONTROL.md` | Global rules, assumptions, execution protocol and change control |
| `01_PRODUCT_REQUIREMENTS.md` | Product definition, users, scope, functional and non-functional requirements |
| `02_UX_SPECIFICATION.md` | Navigation, screen specifications and Midnight Atelier design system |
| `03_SYSTEM_ARCHITECTURE.md` | Architecture, module boundaries, runtime topology and engineering decisions |
| `04_DATA_MODEL_AND_API.md` | Database model, API contracts, job lifecycle and error format |
| `05_EVIDENCE_AND_EXPLANATION_SPEC.md` | Evidence graph, explanation schema, validation and abstention rules |
| `06_PHASE_PLAN.md` | Phases, dependencies, deliverables and exit gates |
| `07_TEST_AND_QUALITY_PLAN.md` | Verification strategy, test cases and release thresholds |
| `08_SECURITY_PRIVACY_AND_LICENSING.md` | Security, privacy, fair-play and dependency/data licensing controls |
| `09_RISK_AND_DECISION_LOG.md` | Risk register and architectural decision records |
| `10_TRACKER_AND_TRACEABILITY.md` | Prompt tracker and requirement-to-test traceability |
| `11_RELEASE_AND_DEPLOYMENT.md` | Release gates, deployment shape and operational checklist |
| `12_SOURCE_REGISTER.md` | Official technical, platform and licensing references checked on 12 December 2026 |
| `prompts/` | Copy-ready, bounded coding / integration / test / audit prompts |
| `contracts/openapi.yaml` | Initial API contract in OpenAPI 3.1 format |
| `schemas/evidence.schema.json` | Evidence object contract |
| `schemas/explanation.schema.json` | Explanation object contract |
| `database/schema.sql` | Initial PostgreSQL schema proposal; convert to Alembic migrations during implementation |

## Non-negotiable product rule

ChessMind is a post-game analysis and private-training learning product. It must not provide engine assistance, suggested moves, or covert automation during live rated games.

## Baseline status

This is a proposed v1.0 baseline generated from the supplied ChessMind product vision. It is not evidence that any code has been implemented. The first coding prompt requires a repository inspection and a report before changes are made. A repository has not been supplied in this task, so no source code, tests, browser behavior, or deployment has been inspected.
