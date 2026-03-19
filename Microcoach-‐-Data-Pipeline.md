# 01 — Microcoach Data Pipeline Overview

## The Four Phases

```
Phase 1 — INGEST
  A PPQ (pre-quiz) Word document is processed to extract misconceptions.
  An excel document is processed to extract sutdent performance.

Phase 2 — UPLOAD
  Quiz data and misconceptions are loaded into the database.

Phase 3 — GENERATE
  AI analyzes the data and generates personalized teaching recommendations.

Phase 4 — POST-ANALYZE
  A POST_PPQ (follow-up quiz) is compared to the pre-quiz student data to measure improvement.
```

Phases 1–3 happen before the teacher sees anything. Phase 4 happens after the teacher has run their intervention activity and students have taken the follow-up quiz.

---

## What we use AI For:

- Identifying and naming misconceptions from quiz response patterns
- Writing descriptions, evidence summaries, and worked examples
- Generating the text and structure of teaching activities
- Labeling student groups (e.g., "Needs Concrete Repair", "Partial Understanding")

# 02 — Data Ingestion

## What Gets Ingested

Three types of files feed the system:

| File | Format | When |
|------|--------|------|
| PPQ Excel | `.xlsx` from Uncommon | Before Phase 3 |
| POST_PPQ Excel | `.xlsx` from Uncommon | After the intervention activity |
| PPQ Word Document | `.docx` — teacher-facing PPQ with questions and answer explanations | Phase 1 (ingest) |
| misconceptions.json | Generated from the PPQ Word document by Phase 1 | Before Phase 3 |

---

## The PPQ Excel File

The Excel file comes in one format used by the district: **Assessment Matrix**.

The parser reads each student's row and extracts:
- Student name and external ID
- Total score (as a fraction, e.g. 0.84)
- Per-question responses (which answer they chose: A, B, C, D)
- Confidence ratings per question (where available)

### Confidence Ratings

Some exports include a confidence column for each question. The confidence value represents how sure the student was of their answer, on a scale of 1–5.

The letters map as follows:

| Letter | Confidence |
|--------|-----------|
| A | 5 (very confident) |
| B | 4 |
| C | 3 |
| D | 1 (not confident) |

When a student selects two adjacent letters (e.g., "AB"), the system averages them (4.5). Non-adjacent pairs (e.g., "AC") are treated as missing.

Confidence data is passed into the LLM analysis to help identify cases where students were *confidently wrong* — a strong signal for deep misconceptions.

---

## What Happens After Ingestion

Once uploaded, the database contains:

- **Classroom** — name, grade, subject, cohort size
- **Students** — name, external ID
- **Session** — week number, topic, CCSS standards
- **Assessment (PPQ)** — questions with correct answers and class % correct
- **StudentResponse** — each student's answers per question
- **Misconception** — initially loaded from `misconceptions.json`; enriched by the LLM in Phase 3

---

## Developer Notes

### We use Claude Code extensively to handle the parsing for these files

### Parser Entry Point
`api/src/seed/upload.ts` — `parseExcelFile()`

### Assessment Matrix Format
- Row 1: `"Assessment Matrix Report: {code}"`
- Row 3: Class % correct per question
- Row 6: Answer key
- Row 7+: Student rows (name @ col 1, externalId @ col 2, totalScore @ col 5)
- Response cells: the student's chosen answer (A–D), or empty if not answered
- Empty response cells return `null` — they do NOT infer a score

### Confidence Column Detection
The parser detects interleaved confidence columns by checking for a blank column header immediately following a question column. If found, it switches to letter-based confidence parsing.

### Student Matching (POST_PPQ)
When uploading POST_PPQ data, the script tries to match students to existing DB records in two ways:
1. By `externalId` (preferred — most reliable)
2. By normalized name — "Last, First M." ↔ "First M. Last" (fallback)

Students who appear in the POST_PPQ but have no matching DB record are skipped silently — they have no "before" baseline.

# 03 — The LLM Pipeline

## Overview

The LLM pipeline is the heart of Phase 3. It takes raw quiz data and produces:
- Named misconceptions with evidence and explanations
- Two teaching activities per misconception (whole class and split class)
- Instructional steps, discussion questions, and worked examples

This all happens in a single script run (`yarn generate`) before the teacher opens the app.

---

## The Four LLM Calls

There are four distinct AI calls, each with a specific job:

```
Call 1: Learning Science Lookup     — What does the Knowledge Graph contain about this CCSS?
Call 2: Misconception Analysis      — What patterns do the quiz results show?
Call 3: Activity Planning           — What types of activities should we create?
Call 4: Activity Generation         — Write the actual activity (×2 per misconception)
Call 5: Activity Verification       - Confirms that the generated activities are valid
```

---

## Call 1 — Learning Science Lookup

**What it does:** For each CCSS standard in the session, fetches a structured summary of that standard's prerequisites and downstream dependencies from the Knowledge Graph.

**Why it matters:** This gives the LLM context about what students need to already know (prerequisite gaps) and what they'll need this concept for in the future (impacted objectives). Without this, generated activities lack instructional context.

**Called:** Once per unique standard, in parallel.

**Input:** A CCSS code (e.g., `A.REI.3`)
**Output:** The standard's description, prerequisite standards, and future-dependent standards

---

## Call 2 — Misconception Analysis

**What it does:** The main diagnostic call. Given the full classroom picture — quiz responses, wrong answer distributions, confidence stats, and session history — the AI identifies the specific misconceptions at play and describes each one in detail.

**Why it matters:** This is where the AI earns its keep. A human teacher might spend hours reviewing quiz data to spot patterns. The AI does it in seconds, and connects patterns to named misconceptions with pedagogical context.

**Called:** Once per session.

**What gets fed in:**
- Classroom profile (grade, subject, cohort size, student list)
- Current session (topic, standards, assessment questions with class % correct per question)
- Session history (prior weeks, for context on what's already been taught)
- **Wrong answer distribution** — for each question, how many students chose each wrong answer
- **Confidence stats** — per question: average confidence, average confidence when correct vs. incorrect, and the % of students who were high-confidence but wrong
- Learning science data from Call 1

**What comes out:**

Each misconception includes:
- `title` — short name (e.g., "Clearing Fractions Incorrectly")
- `description` — explanation of the error pattern
- `ccssStandard` — the standard it maps to
- `severity`, `priority`, `frequency`, `occurrence` — how widespread and serious it is
- `isCore` — whether this is a foundational misconception
- `evidence` — where in the quiz data this shows up, most common error, sample student work
- `successIndicators` — what correct understanding looks like
- `wrongAnswerExplanations` — why students chose each wrong answer
- `correctAnswerSolution` — step-by-step correct approach
- `aiReasoning` — the AI's explanation of its diagnosis

### Developer Note — Confidence Stats Shape

```ts
confidenceStats[]: {
  avgConfidence: number,            // 1–5 across all students
  avgConfidenceCorrect: number,     // avg confidence among students who got it right
  avgConfidenceIncorrect: number,   // avg confidence among students who got it wrong
  highConfWrongPct: number          // % of high-confidence answers that were wrong
}
```

`highConfWrongPct` is the most diagnostic signal — a student who is confidently wrong has a deep misconception, not just a careless error.

---

## Call 3 — Activity Planning

**What it does:** Before generating any activities, the AI is asked to sketch out the *type* of activity it would suggest for each misconception in each format. This is a lightweight "planning" call.

**Why it matters:** Without this step, the two activities generated per misconception can feel repetitive — both might use the same instructional approach. The planning call ensures diversity by providing a structural hint to each generation call.

**Called:** Once per session (covers all misconceptions at once).

**Input:** The list of misconceptions + classroom context (grade, subject, cohort size)
**Output:** One suggested structure per misconception per format:

```
"Clearing Fractions Incorrectly":
  whole_class → "Guided practice with error analysis"
  split_class → "Small group intervention with concrete representations"
```

These hints are passed into Call 4 as soft guidance.

---

## Call 4 — Activity Generation

**What it does:** Writes a complete teaching activity — instructional steps, discussion questions, student groupings, worked examples — for one misconception in one format.

**Called:** Twice per misconception (once for whole class, once for split class).

**What gets fed in:**
- The misconception (full detail from Call 2)
- Learning science context (prerequisites, downstream impacts)
- Classroom context (grade, subject, size)
- The structural hint from Call 3
- Reference examples from the database (`ContextData`) — real lesson plans with similar patterns, filtered by format and strategy
- Any activities already generated for *this* misconception — so the second activity doesn't repeat the first

**What comes out:**

```
title
durationMinutes
format: "Whole class" or "Split class"
summary
activityStructure
strategyTag
instructionalMove
targets
aiReasoning
tabs:
  overview:
    whatStudentsDo[]      ← what students are doing during the activity
    whatYouDo[]           ← what the teacher is doing
  activitySteps:
    incorrectWorkedExamples[]   ← exactly 3 examples showing the target misconception
    coreActivity[]              ← 4–6 instructional steps
    setup[]                     ← 2–3 preparation steps
    discussionQuestions[]       ← 2–3 discussion prompts
  studentGroupings:
    groups[]:
      name                ← e.g., "Needs Concrete Repair"
      description         ← what this group needs
      students: []        ← empty at generation time; filled in algorithmically
```

Note that `students: []` is intentionally empty when the AI generates the activity. Real student names are injected algorithmically after generation — see [04-student-groupings.md](./04-student-groupings.md).

---

## Quality Control

After generation, a separate validation script (`validate-next-steps.ts`) runs a suite of checks on every generated activity:

### Structural Checks
- Exactly 3 incorrect worked examples
- Between 4–6 core activity steps
- 2–3 setup steps, 2–3 discussion questions
- 2–3 student groups
- Student names assigned exactly once (no duplicates or gaps)
- Duration matches allowed buckets

### Content Checks
- No hedging language ("often", "typically", "tend to") in misconception descriptions — the AI must be specific.

## Call 5 - Design Principle Checks
A separate `microcoachLLMVerify` Lambda re-reads each activity and checks:
- Does the activity actually target the stated misconception?
- Does it lead with error-first instruction?
- Does it reference actual class data (PPQ results, response patterns)?
- Are the worked examples mathematically valid?
- Are the "incorrect" examples actually incorrect (not accidentally right)?

# 04 — Running the Pipeline

# Microcoach API — Seed Pipeline

Run from `api/`. Requires `APPSYNC_SECRET_NAME=<SECRETNAME>` exported in your shell.

```bash
yarn cleanup   # delete all DB records (idempotent)
yarn ingest    # PPQ.docx → LLM → misconceptions.json per classroom
yarn upload    # Excel + misconceptions.json → AppSync DB
yarn verify    # check record counts and structure
yarn generate  # DB + student responses → pregeneratedNextSteps per session
yarn validate  # quality-check pregeneratedNextSteps, use --verbose for full list of checks
```

After teachers have run activities and provided post-ppq student data, add student data to /post folder and run:

```bash
yarn post-analyze # ingests Post-PPQ docs and updates student performance data to determine improvements
```

Run in order each week after new PPQ data is added to `Data/`.
