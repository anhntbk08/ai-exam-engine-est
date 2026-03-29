# AI Exam Engine — Task Breakdown & Time Estimation

**Date:** March 29, 2026 | **Tech Stack:** PostgreSQL, MongoDB, Redis, OCR Platform, MiniMax (optional)

---

## Architecture Decisions

| Component | Technology | Language | Why |
|-----------|-----------|----------|-----|
| **Structured data** | PostgreSQL | — | Users, courses, exams, scores, permissions, band levels — relational data with strong consistency |
| **Knowledge Base storage** | MongoDB | — | Flexible schema for diverse IELTS materials (passages, questions, vocabulary, audio refs). Full-text search. Easy to evolve schema as content types grow |
| **Cache & Queue** | Redis | — | Session management, job queue (document migration, AI generation), exam caching, rate limiting |
| **OCR** | External platform (Google Vision / AWS Textract) OR self-hosted (PaddleOCR) | Python | Paper document scanning. Evaluate build vs buy during Phase 0 |
| **AI — Content Generation** | Claude API + GPT-4o mini | Python | Primary: exam/quiz generation, evaluation, scoring |
| **AI — Extension** | MiniMax model | Python | Optional: Writing feedback, Speaking evaluation, custom fine-tuned tasks if Claude/GPT insufficient |
| **Document Parsing** | openpyxl, python-docx | Python | Excel/Word/Google Sheets migration — deterministic, no AI needed |
| **API Gateway & Services** | FastAPI / Express.js | Python + JavaScript | REST APIs, webhook handlers, real-time events |
| **Core Processing Engine** | Custom engine | Golang / Rust | High-performance: batch processing, scoring engine, search indexing, concurrent job execution. Rust for the most performance-critical paths (parsing, scoring) |
| **Frontend** | React / Next.js | JavaScript | Teacher review UI, admin dashboards, embeddable components |

### Language Strategy

| Language | Where | Why |
|----------|-------|-----|
| **Python** | AI/ML layer, OCR, document parsing, prompt engineering | Best AI/ML ecosystem (LangChain, OpenAI SDK, etc.) |
| **JavaScript** | API services, frontend, real-time features | Fast development, React ecosystem, SSR with Next.js |
| **Golang** | Batch processing, job workers, data pipelines, concurrent operations | Excellent concurrency, fast compilation, low memory footprint |
| **Rust** | Scoring engine, search indexing, parsing hot paths, performance-critical core | Zero-cost abstractions, memory safety, maximum throughput |

---

## Task Breakdown

### Month 1-2: Knowledge Base (Week 1-8)

#### Week 1-2: Setup + Document Migration Start

| # | Task | Description | Est. | Owner |
|---|------|------------|------|-------|
| 1.1 | Project scaffolding + DB schemas | Monorepo, Docker Compose, CI/CD, PostgreSQL + MongoDB + Redis schemas | 3d | DevOps + Go/Rust Dev |
| 1.2 | Auth & RBAC | JWT auth, role-based access, per-center permission scoping | 2d | JS Dev |
| 1.3 | File upload service | Upload endpoint (Excel, Word, PDF, images), validation, store originals | 1d | Python Dev |
| 1.4 | Excel + Word parsers | Parse .xlsx (openpyxl) + .docx (python-docx), handle merged cells, tables, formatting | 3d | Python Dev |
| 1.5 | Google Sheets parser | Google Sheets API integration — fetch and parse shared spreadsheets | 1d | Python Dev |
| 1.6 | OCR platform evaluation + integration | Test Google Vision vs PaddleOCR on sample materials. Integrate chosen option | 3d | Python Dev + Lead |
| | **Week 1-2 Total** | | **2 weeks** | |

#### Week 3-5: Classification + Knowledge Base Core

| # | Task | Description | Est. | Owner |
|---|------|------------|------|-------|
| 1.7 | Content structure mapper | Map parsed content → KB schema: identify question types, extract Q&A pairs, passages, vocabulary | 3d | Python Dev |
| 1.8 | Auto-classification + band detection | AI-powered: classify by skill (R/L/W/S), detect band level, tag topic | 2d | Python Dev |
| 1.9 | AI confidence scoring | Score each item (0-100%). Route: ≥95% auto-approve, <95% flag for review | 1d | Python Dev |
| 1.10 | OCR post-processing + pipeline | Text cleanup, layout detection, feed OCR output into classification pipeline | 2d | Python Dev |
| 1.11 | Job queue (Redis/Bull) | Batch import jobs, progress tracking, retry logic, priority queue | 2d | Go/Rust Dev |
| 1.12 | MongoDB CRUD + search | Create/read/update/delete materials. Full-text search. Filter by skill/band/topic | 3d | Go/Rust Dev |
| 1.13 | Knowledge Base API | RESTful API for all KB operations. Pagination, filtering, bulk ops | 2d | JS Dev |
| | **Week 3-5 Total** | | **3 weeks** | |

#### Week 6-8: UI + Testing + Polish

| # | Task | Description | Est. | Owner |
|---|------|------------|------|-------|
| 1.14 | Human review queue UI | Review flagged items, correct classification, approve/reject. Bulk operations | 3d | JS Dev |
| 1.15 | Material browser UI | Browse, search, filter, preview materials. Grid + detail view | 3d | JS Dev |
| 1.16 | Import dashboard | Upload progress, batch status, review queue stats, import history | 2d | JS Dev |
| 1.17 | KB unit + integration tests | Parser tests, classification accuracy tests, API tests, end-to-end import flow | 3d | QA + all |
| 1.18 | Performance tuning | Batch import optimization (Go workers), search indexing, caching | 2d | Go/Rust Dev |
| 1.19 | Bug fixes + polish | Address issues from internal testing | 2d | All |
| | **Week 6-8 Total** | | **3 weeks** | |

**Month 1-2 Deliverable:** Working Knowledge Base — upload Excel/Word/scans → auto-classify → confidence scoring → human review → searchable index.

**Knowledge Base Total: 8 weeks**

---

### Month 3-4: Content Generator (Week 9-16)

#### Week 9-11: AI Generation Engine

| # | Task | Description | Est. | Owner |
|---|------|------------|------|-------|
| 2.1 | Prompt engineering framework | Template system for content types (quiz, exam, reading, writing, speaking). Variable injection. Version control | 2d | Python Dev + Lead |
| 2.2 | KB retrieval layer (RAG) | Query Knowledge Base for relevant materials by skill + band + topic. Context building for AI prompts | 2d | Python Dev |
| 2.3 | Quiz generator | Generate MCQ, T/F, matching, fill-blank from KB materials. Band-appropriate | 2d | Python Dev |
| 2.4 | Reading test generator | Generate passages + question sets. Multiple question types per passage | 2d | Python Dev |
| 2.5 | Writing + Speaking generators | Task 1/2 prompts with model answers. Part 1/2/3 speaking topics with responses | 2d | Python Dev |
| 2.6 | Vocabulary quiz + mock test assembler | Contextualized vocab tests. Full IELTS mock assembly (R/L/W/S balanced) | 2d | Python Dev |
| 2.7 | MiniMax integration | Writing feedback, Speaking evaluation. Fallback if Claude/GPT quality insufficient | 2d | Python Dev |
| | **Week 9-11 Total** | | **3 weeks** | |

#### Week 12-13: Quality Control + Review

| # | Task | Description | Est. | Owner |
|---|------|------------|------|-------|
| 2.8 | AI confidence scoring (generation) | Score generated content quality. Flag low-confidence items | 1d | Python Dev |
| 2.9 | Teacher review workflow UI | Review AI-generated exams, approve/edit/reject. Side-by-side with source materials | 3d | JS Dev |
| 2.10 | Exam preview + testing | Teacher takes generated exam as student would. Verify before publishing | 2d | JS Dev |
| 2.11 | Content versioning | Track versions, rollback capability | 1d | Go/Rust Dev |
| 2.12 | Permission system | Per-center access control, usage limits, approval workflow config, usage tracking | 2d | Go/Rust Dev |
| 2.13 | Admin permission UI | HQ admin: manage center permissions, view usage, set limits | 1d | JS Dev |
| | **Week 12-13 Total** | | **2 weeks** | |

#### Week 14-16: Evaluation + Scoring + Launch

| # | Task | Description | Est. | Owner |
|---|------|------------|------|-------|
| 2.14 | Auto-scoring engine | Instant scoring for MCQ, T/F, matching, fill-blank. Band estimation (Rust for performance) | 2d | Go/Rust Dev |
| 2.15 | AI-assisted Writing scoring | Claude/MiniMax: analyze writing, suggest band score + feedback by IELTS criteria | 2d | Python Dev |
| 2.16 | AI-assisted Speaking scoring | MiniMax/Claude: analyze transcribed responses, suggest band by criteria | 2d | Python Dev |
| 2.17 | Band progression tracker | Track student band over time per skill. Trends, history | 1d | Go/Rust Dev |
| 2.18 | Adaptive recommendations | Recommend next focus area based on scores. Rule-based MVP | 1d | Python Dev |
| 2.19 | Student results dashboard | Band progression chart, skill breakdown, AI recommendations | 2d | JS Dev |
| 2.20 | Integration + E2E testing | Full pipeline: import → KB → generate → score → results. With Core LMS team | 3d | QA + all |
| 2.21 | UAT with pilot center | Real teachers, real materials, real exams. Collect feedback | 3d | All |
| 2.22 | Bug fixes + deploy | Fix critical issues, deploy to all centers | 2d | All |
| | **Week 14-16 Total** | | **3 weeks** | |

**Month 3-4 Deliverable:** Working Content Generator — teachers request exams, AI generates from Knowledge Base, review workflow, auto-scoring, band progression. Full system live.

**Content Generator Total: 8 weeks**

---

### Parallel Track: LMS Integration (Week 5-14, part-time)

*JS Dev + Go/Rust Dev handle this alongside main phases.*

| # | Task | Description | Est. | Owner |
|---|------|------------|------|-------|
| 3.1 | Integration API design | Define API contract with Core LMS team. Endpoints for materials, exams, scores, students | 2d | Lead |
| 3.2 | Student + material sync | Sync student profiles, enrollment from Core LMS. Push approved KB materials back | 2d | Go/Rust Dev |
| 3.3 | Exam delivery API + webhooks | Core LMS requests exams → AI Engine returns. Event-driven: exam_created, score_updated | 2d | Go/Rust Dev |
| 3.4 | Score sync | Push scores, band estimations, progress → Core LMS | 1d | Go/Rust Dev |
| 3.5 | Embeddable UI components | React components for Core LMS: exam player, review UI, band chart, KB browser | 3d | JS Dev |
| 3.6 | Integration testing | End-to-end with Core LMS team. Data flow validation | 2d | QA |
| | **Integration Total** | | **~2 weeks effort** (spread over weeks 5-14) | |

---

### Parallel Track: Infrastructure & Deployment (Week 9-16, part-time)

*DevOps handles this alongside Month 3-4.*

| # | Task | Description | Est. | Owner |
|---|------|------------|------|-------|
| 4.1 | Docker containerization | Dockerfiles for all services (API, workers, OCR). Docker Compose for full stack | 2d | DevOps |
| 4.2 | On-premise deployment package | One-command deploy script. Environment config. Health checks | 2d | DevOps |
| 4.3 | DB migration scripts | PostgreSQL + MongoDB migration/seed scripts. Rollback | 1d | DevOps |
| 4.4 | Monitoring + backup | Prometheus + Grafana. Daily backup (PG + Mongo). Restore tested | 2d | DevOps |
| 4.5 | Security hardening | SSL/TLS, input validation, rate limiting, audit logging | 1d | DevOps + Lead |
| 4.6 | Deploy to 5 centers | Run migration, per-center config, verify, staff training | 3d | DevOps + Lead |
| | **Infra Total** | | **~2 weeks effort** (spread over weeks 9-16) | |

---

## Time Summary

**Target: 4 months total = Month 1-2 (Knowledge Base) + Month 3-4 (Content Generator)**

| Phase | What | Calendar | Duration |
|-------|------|----------|----------|
| **Month 1-2: Knowledge Base** | Setup + Document Migration + OCR + KB Core + KB Testing | Week 1-8 | 8 weeks |
| **Month 3-4: Content Generator** | AI Generation + Quality Control + Evaluation + Scoring | Week 9-16 | 8 weeks |
| **Parallel: LMS Integration** | API layer, data sync, webhooks (runs during Month 2-4) | Week 5-14 | 10 weeks (part-time) |
| **Parallel: Infra + Deploy** | Docker, monitoring, deployment (runs during Month 3-4) | Week 9-16 | 8 weeks (part-time) |
| **Final: UAT + Launch** | Testing with pilot center, deploy to all centers | Week 15-16 | 2 weeks |
| **Total** | | | **~16 weeks (4 months)** |

### How It Fits in 2+2 Months

**Month 1-2 delivers:** A working Knowledge Base — client can upload Excel/Word files and paper scans, see them organized by skill/band/topic, review flagged items, search everything.

**Month 3-4 delivers:** Content Generator on top of the Knowledge Base — teachers request exams, AI generates, review workflow, scoring, band progression. Full system live.

### Gantt View

```
Week:  1  2  3  4  5  6  7  8  9  10 11 12 13 14 15 16
       ║═══ MONTH 1-2: KNOWLEDGE BASE ═══║═══ MONTH 3-4: CONTENT GENERATOR ═══║

Setup  ████
       ├──┤

KB:    Doc Migration + OCR
       ████████████████████████
                              ├──┤
KB:    Core + Search + UI
          ██████████████████████
                              ├──┤
KB:    Testing + Polish
                        ████████

CG:    AI Generation
                              ████████████████████
CG:    Quality Control + Review
                                    ████████████████
CG:    Evaluation + Scoring
                                          ████████████
CG:    Permissions
                                                ██████

Integration (parallel)
                  ████████████████████████████████
Infra + Deploy (parallel)
                              ██████████████████████████
UAT + Launch
                                                ████████
```

---

## Team Allocation

| Role | Languages | Phase 0 | Phase 1 | Phase 2 | Phase 3 | Phase 4 | Phase 5 |
|------|-----------|---------|---------|---------|---------|---------|---------|
| Tech Lead | All | Architecture, OCR eval | Review, decisions | Prompt eng, AI quality | API contract | Security | UAT, deploy |
| Python Dev (AI/ML) | Python | Schema design | Doc migration, parsers, OCR, classification | AI generators, prompt eng, MiniMax | — | — | Bug fixes |
| Go/Rust Dev (Core) | Go, Rust | Redis, queue setup | Batch processing, job workers | Scoring engine, search indexing | Data sync pipelines | Performance tuning | Bug fixes |
| JS Dev (API + Frontend) | JS/TS | Auth, API scaffold | Review queue UI, KB browser, API endpoints | Teacher review, student dashboard, APIs | Embeddable components, webhooks | — | Bug fixes |
| DevOps | Docker, CI/CD | Scaffolding, CI/CD | — | — | — | Docker, deploy, monitoring | Deploy to centers |
| QA | — | — | — | — | Integration tests | Load testing | UAT, regression |

---

## Risk vs Time Trade-offs

| Decision | Option A (Faster) | Option B (Better) | Recommendation |
|----------|------------------|-------------------|----------------|
| OCR | Use Google Vision API ($) | Self-host PaddleOCR (0 cost, more setup) | **Phase 0: evaluate both, decide by Week 2** |
| MiniMax | Skip in MVP, add later | Integrate in Phase 2 for Writing/Speaking | **Defer to Phase 2 — only if Claude/GPT quality insufficient** |
| Search | MongoDB text search (basic) | Elasticsearch (powerful) | **MongoDB first, migrate to ES if needed** |
| Adaptive engine | Rule-based (simple) | ML-based (complex) | **Rule-based MVP, ML in Phase 2** |
| Full mock test | Manual assembly | Auto-balanced assembly | **Auto-balanced — worth the 2 extra days** |

---

## Dependencies & Blockers

| Dependency | Blocks | Mitigation |
|-----------|--------|-----------|
| Sample IELTS materials from client | Phase 1 (can't test parsers without real data) | Request materials in Phase 0 |
| Core LMS API contract | Phase 3 (integration) | Agree on contract by Week 6. Mock API for early development |
| OCR platform decision | Phase 1B tasks | Decide by end of Week 2 |
| MiniMax API access | Phase 2 tasks 2.9, 2.15, 2.16 | Request access early. Claude/GPT as fallback |
| Client hardware specs | Phase 4 (deployment) | Survey centers by Week 8 |

---

## Total Effort Estimation

| Role | Languages | Month 1-2 | Month 3-4 | Parallel | Total |
|------|-----------|-----------|-----------|----------|-------|
| Python Dev (AI/ML) | Python | 35d (parsers, OCR, classification) | 25d (generators, scoring, MiniMax) | — | **60d** |
| Go/Rust Dev (Core) | Go, Rust | 15d (queue, workers, search) | 15d (scoring engine, sync) | 5d (integration APIs) | **35d** |
| JS Dev (API + Frontend) | JS/TS | 20d (auth, APIs, KB UI, review UI) | 15d (teacher review, dashboard, admin) | 5d (embeddable components) | **40d** |
| DevOps | Docker, CI/CD | 3d (scaffolding) | — | 10d (Docker, deploy, monitoring) | **13d** |
| QA | — | 5d (KB testing) | 5d (CG testing) | 3d (integration, UAT) | **13d** |
| Tech Lead | All | 8d (arch, OCR eval, review) | 8d (prompt eng, quality) | 4d (API contract, security) | **20d** |
| **Total** | | **86d** | **68d** | **27d** | **~181 person-days** |

With a team of 5-6 people working in parallel: **16 calendar weeks (4 months)**.

### Why Multi-Language?

- **Python** for AI/ML — no compromise on ecosystem (LangChain, OpenAI SDK, HuggingFace, PaddleOCR)
- **Go** for concurrent operations — batch processing 1000s of documents, job workers, data pipelines
- **Rust** for the hot path — scoring engine processes exam results in microseconds, not milliseconds. Search indexing at scale.
- **JavaScript** for rapid UI development — React ecosystem, SSR, real-time features
