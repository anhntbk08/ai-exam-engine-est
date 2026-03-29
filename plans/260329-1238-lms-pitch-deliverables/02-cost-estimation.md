# Cost Estimation: AI Exam Engine + LMS Integration

**Client:** [IELTS Center Chain] | **Date:** March 29, 2026 | **Version:** 4.0

---

## Scope of Work

We are building **2 things** and integrating them with the Core LMS:

| # | Deliverable | What It Does |
|---|------------|-------------|
| 1 | **AI Exam Engine** | Contains two sub-modules: (a) **Knowledge Base** — OCR (scan paper docs) + Document Migration (Excel/Word/Google Sheets → structured database), AI confidence scoring, human review queue; (b) **Content Generator** — reads Knowledge Base → generates exams, quizzes, exercises by band level, teacher review workflow, per-center permission control, evaluation & scoring. |
| 2 | **LMS Integration** | Connect AI Exam Engine (Knowledge Base + Content Generator) with the Core LMS modules. API layer, data sync, UI embedding. |

**Out of scope:** Core LMS, Learning Platform, Multi-Center System.

---

## 1. Development Cost (Build Phase)

### MVP — 4-6 Months | Team: 5-7 People

| Deliverable | What's Included | Timeline | Cost (USD) |
|-------------|----------------|----------|-----------|
| **AI Exam Engine** | Two sub-modules: | 8 weeks | $30,000-44,000 |
| &nbsp;&nbsp;↳ *Knowledge Base* | Document Migration (Excel/Word/Sheets parser), OCR pipeline (scan → text), structured indexing by skill/band/topic, AI confidence scoring (95% threshold), human review queue, search | | *$15,000-22,000* |
| &nbsp;&nbsp;↳ *Content Generator* | Content generation (exams, quizzes, exercises), band level matching (3.0-8.5), teacher review workflow, per-center permission control, evaluation & scoring, adaptive recommendations | | *$15,000-22,000* |
| **LMS Integration** | API layer for LMS connection, data sync (materials, scores, student progress), UI components for embedding in existing LMS, webhook/event system | 4 weeks | $8,000-14,000 |
| Infrastructure & DevOps | CI/CD, Docker packaging, monitoring, deployment scripts | 3 weeks | $5,000-8,000 |
| Testing & QA | Unit tests, integration, API testing, UAT | 4 weeks | $5,000-8,000 |
| **Total** | | **4-6 months** | **$48,000-74,000** |

### Cost Breakdown (Visual)

```
AI Exam Engine          ████████████████████████████████████████  $30-44K  (62%)
  ↳ Knowledge Base        ██████████████████████  $15-22K  (31%)
  ↳ Content Generator     ██████████████████████  $15-22K  (31%)
LMS Integration         ██████████████░░░░░░░  $8-14K   (17%)
Infra + DevOps          ██████████░░░░░░░░░░░  $5-8K    (10%)
Testing & QA            ██████████░░░░░░░░░░░  $5-8K    (10%)
```

**Key insight:** AI Exam Engine (Knowledge Base + Content Generator) = 62% of cost. This is the core IP and differentiator. Integration is a standard engineering task.

### Team Composition (Vietnam Market Rates)

| Role | Count | Monthly Rate (USD) | Focus |
|------|-------|-------------------|-------|
| Tech Lead / Architect | 1 | $4,500-6,500 | Architecture, AI integration, quality |
| Backend Developers | 2 | $2,500-4,000 each | Knowledge Base, AI Engine, APIs |
| Frontend Developer | 1 | $2,500-3,500 | Review UI, admin dashboards, integration UI |
| DevOps Engineer | 0.5 | $3,000-4,500 | Docker, deployment, monitoring |
| QA Tester | 0.5 | $1,500-2,500 | Testing, UAT |
| **Monthly Team Cost** | **5-6** | **$16,500-25,000** | |

---

## 2. Deployment Cost (Per Center)

| Item | Cost (USD) | Notes |
|------|-----------|-------|
| Docker deployment (AI Exam Engine) | $500-1,000 | On-premise at center |
| Knowledge Base initial migration | $500-1,500 | Parse all existing Excel/Word/Sheets |
| OCR initial batch (if paper materials) | $300-800 | Scan + process existing paper docs |
| Integration with center's LMS | $500-1,500 | Connect APIs, configure data sync |
| Staff training | $300-500 | How to use import, review, generate |
| **Per Center Total** | **$2,100-5,300** | One-time |
| **5 Centers Total** | **$10,500-26,500** | One-time |

---

## 3. Monthly Operating Cost (All 5 Centers)

### By Component

| Component | Monthly Cost | Why |
|-----------|-------------|-----|
| **AI Exam Engine — API calls** | $155-315 | Claude + GPT-4o mini for content generation + evaluation + confidence scoring |
| &nbsp;&nbsp;↳ *Knowledge Base — AI scoring* | *$5-15* | Confidence scoring for new imports |
| &nbsp;&nbsp;↳ *Content Generator — generation* | *$150-300* | Exam generation + evaluation API calls |
| **Cloud backup** | $50-100 | Disaster recovery (optional) |
| **Monitoring** | $20-50 | Health checks, alerts |
| **Support engineer (0.5 FTE)** | $1,500-3,000 | Bug fixes, helpdesk, updates |
| **Total Monthly** | **$1,725-3,465** | |

### Summary

| | Monthly | Annual |
|---|---------|--------|
| **All 5 centers** | **$1,725-3,465** | **$20,700-41,580** |
| **Per center** | **$345-693** | **$4,140-8,316** |

**Key insight:** Only AI API costs are recurring and variable. Everything else runs on-premise. Total AI cost for 5 centers is just $155-315/month.

---

## 4. AI API Cost — Detailed Breakdown

### AI Exam Engine — Knowledge Base Sub-module (Import + Scoring)

| Task | Method | Monthly Cost |
|------|--------|-------------|
| Parse Excel/Word/Sheets | Python parser (openpyxl, python-docx) | $0 (built-in) |
| OCR (paper scans) | PaddleOCR self-hosted | $0 (runs on server) |
| AI confidence scoring | Claude API (classify + tag) | $5-15 |
| **Knowledge Base sub-module total** | | **$5-15/mo** |

### AI Exam Engine — Content Generator Sub-module (Generation + Evaluation)

| Content Type | Tokens/Item | Monthly Volume (5 centers) | Monthly Cost |
|--------------|-------------|---------------------------|-------------|
| Quiz (5 questions) | ~500 tokens | 200 quizzes | $2-8 |
| Full mock exam (40 questions) | ~5,000 tokens | 50 exams | $5-20 |
| Reading passage + questions | ~3,000 tokens | 100 sets | $5-15 |
| Writing feedback (evaluation) | ~1,000 tokens | 500 submissions | $10-30 |
| **Content Generator sub-module total** | | | **$22-73/mo** |

### Scaling Projection

| Scale | Monthly AI Cost | Per Center | Notes |
|-------|----------------|-----------|-------|
| 5 centers | $27-88 | $5-18 | MVP launch |
| 10 centers | $55-180 | $5-18 | Year 1-2 |
| 20 centers | $110-360 | $5-18 | Year 2-3 |
| 50 centers | $275-900 | $5-18 | At scale |

**Cost per center stays flat.** Each center generates roughly the same volume.

---

## 5. Total Cost Summary

### Year 1: Build + Deploy 5 Centers

| Category | Cost (USD) |
|----------|-----------|
| Development (AI Exam Engine + Integration) | $48,000-74,000 |
| Deployment (5 centers) | $10,500-26,500 |
| Annual operating cost | $20,700-41,580 |
| **Year 1 Total** | **$79,200-142,080** |

### Year 2: Operate + Expand to 8-10 Centers

| Category | Cost (USD) |
|----------|-----------|
| New center deployments (3-5 centers) | $6,300-26,500 |
| Feature development (Phase 2 improvements) | $20,000-40,000 |
| Annual operating cost (8-10 centers) | $33,120-66,240 |
| **Year 2 Total** | **$59,420-132,740** |

### Year 3: Operate + Scale

| Category | Cost (USD) |
|----------|-----------|
| New center deployments (2-3 centers) | $4,200-15,900 |
| Feature development (OCR improvements, advanced AI) | $15,000-30,000 |
| Annual operating cost (10-13 centers) | $41,400-82,800 |
| **Year 3 Total** | **$60,600-128,700** |

### 3-Year Total Cost of Ownership

| | Low Estimate | High Estimate |
|---|---|---|
| **3-Year TCO** | **$199,220** | **$403,520** |
| **Average per year** | **$66,407** | **$134,507** |
| **Per center per year (at 13)** | **$5,100** | **$10,350** |

---

## 6. Revenue Model for Your Company

### Partnership Pricing Structure

| Revenue Stream | Suggested Pricing | Annual Revenue (5 centers) |
|---------------|------------------|--------------------------|
| Initial build fee (AI Exam Engine + Integration) | $55,000-80,000 | One-time |
| Per-center deployment + migration | $3,000-6,000 | $15,000-30,000 (one-time) |
| Monthly support per center | $400-1,200 | $24,000-72,000 |
| Feature development | $50-80/hour | Variable |
| Content migration batches | $0.10-0.30/page | Variable |

### Projected Revenue (Year 1-3)

| Year | Centers | Build/Deploy Revenue | Monthly Support Revenue | Total |
|------|---------|---------------------|------------------------|-------|
| Year 1 | 5 | $70,000-110,000 | $24,000-72,000 | $94,000-182,000 |
| Year 2 | 8-10 | $9,000-30,000 | $38,400-144,000 | $47,400-174,000 |
| Year 3 | 10-13 | $6,000-18,000 | $48,000-187,200 | $54,000-205,200 |
| **3-Year Total** | | | | **$195,400-561,200** |

### Your Margin Analysis

| | Low | High |
|---|---|---|
| 3-Year Revenue | $195,400 | $561,200 |
| 3-Year Cost (your team + infra) | $130,000 | $280,000 |
| **3-Year Gross Profit** | **$65,400** | **$281,200** |
| **Margin** | **33%** | **50%** |

---

## Comparison: What Client Pays vs What Client Saves

| | Year 1 | Year 2 | Year 3 |
|---|--------|--------|--------|
| **Client pays us** | $79K-142K | $59K-133K | $61K-129K |
| **Client saves (data entry team replaced)** | $90K+ | $162K+ (9 centers) | $208K+ (13 centers) |
| **Client saves (teacher exam creation time)** | $90K+ | $162K+ | $208K+ |
| **Net benefit to client** | **Positive by Month 8-12** | **$130K-190K net positive** | **$225K-290K net positive** |

---

## Unresolved Questions

1. What LMS does the client use (or plan to use)? Affects integration complexity.
2. How many Excel/Word/Sheets files need initial migration?
3. How much paper material needs OCR scanning?
4. Current monthly cost of data entry team? (for exact ROI calc)
5. Preferred payment milestones for the build phase?
6. Does the client want us to recommend/select the LMS, or is that decided?
