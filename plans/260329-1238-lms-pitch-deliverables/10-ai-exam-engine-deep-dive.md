# AI Exam Engine — Deep Dive

**For:** [Cofounder Name] | **Date:** March 29, 2026

---

## What Is the AI Exam Engine?

The AI Exam Engine is one of four modules inside your IELTS LMS — and it is the core differentiator. It contains two sub-modules that work together: the **Knowledge Base** and the **Content Generator**.

**The two sub-modules and how they relate:**
- **Knowledge Base** (sub-module A) — stores, organizes, and indexes all center materials (fed by Document Migration and OCR). AI confidence scoring: 95%+ auto-approved, below 95% flagged for human review. The richer the Knowledge Base, the better the Content Generator performs.
- **Content Generator** (sub-module B) — reads from the Knowledge Base, generates new exams/quizzes/exercises by band level, runs quality control, manages the teacher review workflow, and evaluates student results.

The AI Exam Engine is a single integrated module — the Knowledge Base and Content Generator are not separate modules; they are tightly coupled sub-modules within it.

Everything else in the LMS (course management, enrollment, video lessons, dashboards) is standard. The AI Exam Engine with its integrated Knowledge Base + Content Generator is what makes your system unique — no competitor has this.

---

## What the AI Exam Engine Actually Does

### Step 1: Read from the Knowledge Base

When a teacher (or the system automatically) requests new content, the AI Exam Engine:
- Receives a request: "Reading test, Band 6.0, topic: Environment"
- Queries the Knowledge Base for relevant materials matching those parameters
- Retrieves questions, passages, vocabulary, and context from the structured repository

The AI Exam Engine never touches raw Excel or Word files. By the time it reads anything, the Knowledge Base has already imported, structured, and quality-checked those materials.

---

### Step 2: Generate Content

Using the retrieved materials as a foundation, the AI creates brand-new content:

| Content Type | Time to Create (Manual) | Time with AI | Savings |
|-------------|------------------------|-------------|---------|
| Quiz (5 questions) | 30-60 min | 5 min + 10 min review | 80% |
| Full mock exam (40 questions) | 3-4 hours | 5 min + 25 min review | 85% |
| Reading passage + questions | 1-2 hours | 5 min + 15 min review | 80% |
| Writing prompt + model answer | 1 hour | 5 min + 10 min review | 75% |
| Vocabulary quiz (contextualized) | 30 min | 2 min + 5 min review | 75% |

**What it can generate:**
- Full IELTS mock tests (Reading, Listening, Writing, Speaking)
- Practice exercises by skill and band level
- Contextualized vocabulary quizzes
- Writing prompts with model answers
- Progress-based next exercises (adaptive difficulty)

**Band Level Mapping:**
```
Band 3.0-4.0  →  Foundation (basic vocab, simple grammar)
Band 4.5-5.5  →  Intermediate (academic vocab, complex sentences)
Band 6.0-6.5  →  Upper-Intermediate (paraphrasing, coherence)
Band 7.0-7.5  →  Advanced (idiomatic, nuanced arguments)
Band 8.0-8.5  →  Expert (near-native, sophisticated expression)
```

---

### Step 3: Quality Control and Teacher Review

Every piece of AI-generated content goes through a confidence check before reaching students:

- AI assigns a confidence score to every generated item
- High confidence → auto-approved (teacher can still review)
- Lower confidence → mandatory teacher review before students see it
- Teachers can edit, adjust, or reject any AI-generated content
- System learns from teacher corrections over time

**Permission control:**
- Headquarters decides which centers can use the AI Exam Engine
- Usage limits per center (controls AI API costs)
- Approval workflow customizable per center (auto-approve vs mandatory review)

---

### Step 4: Evaluate Student Results

After students complete exams and exercises, the AI Exam Engine assesses performance:

- Scores responses automatically (MCQ, T/F, matching — instant)
- AI-assisted scoring for Writing and Speaking (suggests band score + feedback)
- Tracks band progression over time — charts for students and teachers
- Identifies strengths and weaknesses per skill
- Recommends next focus area: "Strong in Reading (6.5), weak in Listening (5.0) — focus on Listening"
- Adaptive placement tests that adjust difficulty based on student responses

**What this means for the business:**
- Students see measurable progress → higher satisfaction and retention
- Teachers spend less time grading → more time teaching
- Parents/students can see band improvement charts → justifies tuition
- Center managers can compare student outcomes across locations

---

## How It Fits Into the Big Picture

*(See Mermaid diagram in HTML version)*

The full data flow across all 4 modules:

```
Document Migration (Excel/Word/Sheets)
        │
        ▼
┌───────────────────────────────────────────┐
│              AI Exam Engine               │
│                                           │
│  Knowledge Base ◄── Results feed back     │
│       │         (improving future content) │
│       ▼                                   │
│  Content Generator                        │
│    │             │                        │
│    ▼             ▼                        │
│  Generate     Evaluate                    │
│  Content      Results                     │
└───────────────────────────────────────────┘
        │
        ▼
Learning Platform (students take exams, view progress)
        │
        ▼
   Core LMS (manages teachers, enrollment, scheduling, reporting)
        │
        ▼
Multi-Center System (HQ dashboard, per-center deployment)
```

The AI Exam Engine is the **core differentiator**. The Knowledge Base sub-module is what gives it power — the more materials in the Knowledge Base, the better the Content Generator performs. Together they form the moat that no generic LMS can replicate.

---

## Cost of the AI Exam Engine Specifically

### Build Cost (within the MVP)

| Component | Cost (USD) | Notes |
|-----------|-----------|-------|
| Knowledge Base sub-module (Document Migration + indexing) | $8,000-12,000 | Parser, import pipeline, indexing |
| Content Generator sub-module (AI integration + review workflow) | $6,000-10,000 | AI prompting, quality control, review workflow |
| Evaluation module (within Content Generator) | $4,000-8,000 | Scoring, band mapping, adaptive logic |
| **AI Exam Engine Total** | **$18,000-30,000** | ~25% of total MVP cost |

### Monthly Running Cost (AI API)

| Scale | Monthly AI Cost | What it covers |
|-------|----------------|---------------|
| 5 centers | $22-73 | Exam generation + writing feedback |
| 10 centers | $45-150 | Same, doubled |
| 20 centers | $90-300 | Still very affordable |

**Compare to:** the current cost of a data entry team + teacher hours spent on manual exam creation. The AI Exam Engine pays for itself within the first month of operation.

---

## What Makes This Defensible

1. **The Knowledge Base sub-module is the moat** — The Knowledge Base is built from your center's own content. A competitor using the same AI cannot replicate your years of accumulated IELTS materials and teaching methodology. The Content Generator is only as good as the Knowledge Base that feeds it.

2. **Gets better over time** — Every teacher correction improves the Content Generator. Every new material uploaded expands the Knowledge Base. The more you use it, the better the AI Exam Engine gets.

3. **Lock-in through value** — Once your materials are structured in the Knowledge Base and the AI Exam Engine is generating from them, switching to a generic LMS means losing all that organization and AI capability.

4. **Scales with zero marginal content cost** — Opening center #10 doesn't require creating new materials. The Knowledge Base serves all centers. Only AI API costs scale, and those are minimal.

---

## Questions to Discuss

1. How are your Google Sheets currently structured? (determines migration complexity)
2. How many distinct materials/exam sets exist across all centers?
3. Which skills generate the most exam creation workload? (prioritize for MVP)
4. Who should have permission to generate AI content at each center?
5. What's the current monthly cost of data entry staff?
6. Do you want AI-assisted Writing/Speaking scoring in Phase 1 or Phase 2?
