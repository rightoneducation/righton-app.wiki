# MicroCoach — Data Pipeline Overview

### Contents

- [Introduction](#introduction)
  - [The Four Phases](#the-four-phases)
  - [What We Use AI For](#what-we-use-ai-for)
- [Data Ingestion](#data-ingestion)
  - [What Gets Ingested](#what-gets-ingested)
  - [What Happens After Ingestion](#what-happens-after-ingestion)
- [The Data Generation Pipeline](#the-data-generation-pipeline)
  - [Call 1 — Learning Science Lookup](#call-1--learning-science-lookup)
  - [Call 2 — Misconception Analysis](#call-2--misconception-analysis)
  - [Call 3 — Activity Planning](#call-3--activity-planning)
  - [Call 4 — Activity Generation](#call-4--activity-generation)
  - [Call 5 — Design Principle Checks](#call-5--design-principle-checks)
  - [Call 6 — Evaluate Outputs via 3rd Party Tool](#call-67---3rd-party-evaluationregeneration)
  - [Call 7 — Regenerate Outputs Based on Evaluation](#call-67---3rd-party-evaluationregeneration)
  - [Structural Validation](#structural-validation)
- [The Post-Activity Pipeline](#the-post-activity-pipeline)
- [Running the Pipeline](#running-the-pipeline)

---

## Introduction

This wiki article describes the MicroCoach data pipeline, which transforms classroom assessment data - Power Practice Quiz (PPQ hereafter) results and associated materials - into structured insights about student misconceptions and generates targeted instructional activities. The system also supports post-intervention analysis by comparing pre- and post-quiz performance to estimate learning impact. The goal of the pipeline is to provide teachers with actionable, data-driven support for addressing specific learning gaps at scale.

### The Four Phases

| Phase | Name | What Happens |
|-------|------|-------------|
| **1** | **Ingest** | A PPQ Word document and Excel file are processed to extract misconceptions and student performance |
| **2** | **Upload** | Quiz data and misconceptions are loaded into the database |
| **3** | **Generate** | AI analyzes the data and generates personalized teaching recommendations |
| **4** | **Post-Analyze** | A POST_PPQ follow-up quiz is compared to pre-quiz data to measure improvement |

Phases 1–3 happen before the teacher sees anything. Phase 4 happens after the teacher has run their intervention activity and students have taken the follow-up quiz.

### What We Use AI For

- Identifying and naming misconceptions from quiz response patterns
- Writing descriptions, evidence summaries, and worked examples
- Generating the text and structure of teaching activities
- Labeling student groups (e.g., "Needs Concrete Repair", "Partial Understanding")

---

## Data Ingestion

### What Gets Ingested

| File | Format | When |
|------|--------|------|
| PPQ Excel | `.xlsx` containing a structured summary of student responses per question, including correctness, selection patterns, and self-reported confidence levels (where available) | During Data Ingest |
| PPQ Word Document | `.docx` acting as a structured exemplar containing multiple-choice questions, correct answers, step-by-step solutions for correct responses, and distractor options with explanations | During Data Ingest |
| misconceptions.json | Generated from the PPQ Word document by Phase 1 | During Generation |
| POST_PPQ Excel | `.xlsx` containing follow-up student performance data from Uncommon | After the intervention activity |

### What Happens After Ingestion

Once uploaded, the database contains:

| Record | Contents |
|--------|----------|
| **Classroom** | Name, grade, subject, cohort size |
| **Students** | Name, external ID |
| **Session** | Week number, topic, CCSS standards |
| **Assessment (PPQ)** | Questions with correct answers and class % correct |
| **StudentResponse** | Each student's answers per question |
| **Misconception** | Initially loaded from `misconceptions.json`; enriched by the LLM in Phase 3 |

---

## The Data Generation Pipeline

The generation pipeline begins after ingesting the data. It takes raw quiz data and produces named misconceptions, two teaching activities per misconception, and all instructional content. This runs once via `yarn generate` before the teacher opens the app.

### The Seven Generation Calls

| Call | Name | Job |
|------|------|-----|
| **1** | [Learning Science Lookup](https://github.com/rightoneducation/righton-app/wiki/Microcoach-%E2%80%90-Appendix-%E2%80%90-Prompts-and-Configs#call-1--learning-science-lookup) | What does the 3rd party learning science database contain about this CCSS standard? |
| **2** | [Misconception Analysis](https://github.com/rightoneducation/righton-app/wiki/Microcoach-%E2%80%90-Appendix-%E2%80%90-Prompts-and-Configs#call-2--misconception-analysis) | What patterns do the quiz results show? |
| **3** | [Activity Planning](https://github.com/rightoneducation/righton-app/wiki/Microcoach-%E2%80%90-Appendix-%E2%80%90-Prompts-and-Configs#call-3--activity-planning) | What types of activities should we create? |
| **4** | [Activity Generation](https://github.com/rightoneducation/righton-app/wiki/Microcoach-%E2%80%90-Appendix-%E2%80%90-Prompts-and-Configs#call-4--activity-generation) | Write the actual activity (×2 per misconception) |
| **5** | [Activity Verification](https://github.com/rightoneducation/righton-app/wiki/Microcoach-%E2%80%90-Appendix-%E2%80%90-Prompts-and-Configs#call-5--activity-verification) | Confirm the generated activities are valid |
| **6** | [Evaluate Outputs via 3rd Party Tool](https://github.com/rightoneducation/righton-app/wiki/MicroCoach-%E2%80%90-Appendix-%E2%80%90-Prompts-and-Configs#call-6--evaluate-outputs-via-3rd-party-tool) | Evaluate output for quality using 3rd party tool |
| **7** | [Regenerate Outputs Based on Evaluation](https://github.com/rightoneducation/righton-app/wiki/MicroCoach-%E2%80%90-Appendix-%E2%80%90-Prompts-and-Configs#call-7---regenerate-outputs-based-on-evaluation:~:text=Call%207%20%E2%80%94%20Regenerate%20Outputs%20Based%20on%20Evaluation) | If quality fails, regenerate using output from 3rd party tool |


#### Call 1 — [Learning Science Lookup](https://github.com/rightoneducation/righton-app/wiki/Microcoach-%E2%80%90-Appendix-%E2%80%90-Prompts-and-Configs#call-1--learning-science-lookup)

For each CCSS standard in the session, fetches a structured summary of prerequisites and downstream dependencies from the 3rd party learning science database. This gives the LLM context about what students need to already know and what they'll need this concept for in the future.

**Called:** Once per unique standard, in parallel.
**Input:** A CCSS code (e.g., `A.REI.3`)
**Output:** The standard's description, prerequisite standards, and future-dependent standards

#### Call 2 — [Misconception Analysis](https://github.com/rightoneducation/righton-app/wiki/Microcoach-%E2%80%90-Appendix-%E2%80%90-Prompts-and-Configs#call-2--misconception-analysis)

The main diagnostic call. Given the full classroom picture, the AI identifies the specific misconceptions at play and describes each one in detail.

**Called:** Once per session.

**What gets fed in:**
- Classroom profile (grade, subject, cohort size, student list)
- Current session (topic, standards, questions with class % correct)
- Session history (prior weeks, for context on what's already been taught)
- Wrong answer distribution — for each question, how many students chose each wrong answer
- Confidence stats — average confidence when correct vs. incorrect, and % of students who were high-confidence but wrong
- Learning science data from Call 1

**What comes out per misconception:**
- `title` — short name (e.g., "Clearing Fractions Incorrectly")
- `description` — explanation of the error pattern
- `evidence` — where in the quiz data this shows up, most common error, sample student work
- `successIndicators` — what correct understanding looks like
- `wrongAnswerExplanations` — why students chose each wrong answer
- `correctAnswerSolution` — step-by-step correct approach

> **Confidence signal:** The most diagnostic input is `highConfWrongPct` — the percentage of high-confidence answers that were wrong. A student who is confidently wrong has a deep misconception, not a careless error.

#### Call 3 — [Activity Planning](https://github.com/rightoneducation/righton-app/wiki/Microcoach-%E2%80%90-Appendix-%E2%80%90-Prompts-and-Configs#call-3--activity-planning) (ensures more diverse activities)

Before generating activities, the AI sketches the *type* of activity it would suggest for each misconception in each format. Without this, the two activities per misconception can feel repetitive. The planning call ensures diversity by providing a structural hint to each generation call.

**Called:** Once per session.
**Input:** Misconception list + classroom context
**Output:** One suggested structure per misconception per format (e.g., `"Guided practice with error analysis"`)

#### Call 4 — [Activity Generation](https://github.com/rightoneducation/righton-app/wiki/Microcoach-%E2%80%90-Appendix-%E2%80%90-Prompts-and-Configs#call-4--activity-generation)

Writes a complete teaching activity for one misconception in one format.

**Called:** Twice per misconception (whole class and split class).

**What gets fed in:**
- The misconception (full detail from Call 2)
- Learning science context
- The structural hint from Call 3
- Reference examples from the database — real lesson plans filtered by format and strategy
- Any activities already generated for this misconception, so the second doesn't repeat the first

**Key output structure:**
- `incorrectWorkedExamples[]` — exactly 3 examples showing the target misconception error
- `coreActivity[]` — 4–6 instructional steps
- `studentGroupings.groups[]` — group names and descriptions, with `students: []` intentionally empty (filled in algorithmically — see [04-student-groupings.md](./04-student-groupings.md))

> **Why incorrect examples come first:** Students learn more from analyzing their own error patterns than from being shown the right answer. The validation script enforces that exactly 3 incorrect examples are always present.

#### Call 5 — [Design Principle Checks](https://github.com/rightoneducation/righton-app/wiki/Microcoach-%E2%80%90-Appendix-%E2%80%90-Prompts-and-Configs#call-5--activity-verification)

A separate `microcoachLLMVerify` Lambda re-reads each activity and checks:
- Does the activity actually target the stated misconception?
- Does it lead with error-first instruction?
- Does it reference actual class data (PPQ results, response patterns)?
- Are the worked examples mathematically valid?
- Are the "incorrect" examples actually incorrect (not accidentally right)?

#### Call 6/7 - [3rd Party Evaluation](https://github.com/rightoneducation/righton-app/wiki/MicroCoach-%E2%80%90-Appendix-%E2%80%90-Prompts-and-Configs#call-6--evaluate-outputs-via-3rd-party-tool)/[Regeneration](https://github.com/rightoneducation/righton-app/wiki/MicroCoach-%E2%80%90-Appendix-%E2%80%90-Prompts-and-Configs#call-7---regenerate-outputs-based-on-evaluation:~:text=Call%207%20%E2%80%94%20Regenerate%20Outputs%20Based%20on%20Evaluation)

The content that is output from this data pipeline will be used by teachers and shown to students. As such, we want to ensure that the content and complexity of these outputs is aligned to the classroom setting that it will eventually reach. We use a 3rd party tool to run an evaluation of this text, which provides verbose output. If the quality metrics fail, we can use that verbose output as a rubric that we can pass to the LLM, which greatly simplifies the regeneration process. This two step process ensures that the output from this pipeline has been further vetted, and that we can regenerate explicitly against those 3rd party standards as required. 

### Structural Validation

After generation, a validation script checks every activity for:
- Exactly 3 incorrect worked examples
- 4–6 core activity steps, 2–3 setup steps, 2–3 discussion questions
- 2–3 student groups with all students assigned exactly once
- No hedging language ("often", "typically", "tend to") in misconception descriptions

## The Post-Activity Pipeline

After a teacher runs an intervention activity and students take the follow-up quiz, a POST_PPQ Excel file is exported from Uncommon and placed in the session's `post/` folder. Running `yarn post-analyze` then handles everything in two steps.

**Step 1 — Ingest POST_PPQ data.** The script parses the Excel file, creates a POST_PPQ Assessment record, and uploads each student's responses. If a previous upload exists with empty response data (e.g. the file wasn't filled in correctly), it automatically deletes and re-uploads. Only students already in the class roster are matched — students in the follow-up file who are not in the roster are skipped.

**Step 2 — Compute improvement per misconception.** For each misconception, the script uses the activity student groupings from the Prepare tab as the "before" picture — specifically, all students in Groups A and B (everyone except the strongest group). It then checks each of those students' POST_PPQ scores against a 60% mastery threshold and classifies them as improved, still needing support, or newly surfaced. Students who were absent during the original PPQ (and therefore not placed in any group) are also checked: if they took the POST_PPQ and scored below 60%, they are flagged as still needing support. Only students who took both assessments are counted in the mastery percentages. The results — including class mastery before/after and student-level breakdowns — are saved back to the session and appear immediately on the Reflect tab.

---

## Running the Pipeline

Run from `api/`. Requires `APPSYNC_SECRET_NAME=<SECRETNAME>` exported in your shell.

```bash
yarn cleanup      # delete all DB records (idempotent)
yarn ingest       # PPQ.docx → LLM → misconceptions.json per classroom
yarn upload       # Excel + misconceptions.json → AppSync DB
yarn verify       # check record counts and structure
yarn generate     # DB + student responses → pregeneratedNextSteps per session
yarn validate     # quality-check pregeneratedNextSteps
```

After teachers have run activities and post-PPQ student data is available:

```bash
yarn post-analyze # ingest POST_PPQ data and compute improvement metrics
```

Run in order each week after new PPQ data is added to `Data/`.


# MicroCoach — Appendix: Prompts & Configs

This document contains the full text of every LLM prompt and configuration file used in the MicroCoach pipeline. It is a reference copy — the source of truth is the Lambda source files in `api/amplify/backend/function/`.

### Contents

- [Call 1 — Learning Science Lookup](#call-1--learning-science-lookup)
- [Call 2 — Misconception Analysis](#call-2--misconception-analysis)
  - [System Prompt](#system-prompt)
  - [User Prompt](#user-prompt)
  - [Configuration](#configuration-microcoachllmanalysissrcutilconfigjson)
- [Call 3 — Activity Planning](#call-3--activity-planning)
  - [System Prompt](#system-prompt-1)
  - [User Prompt](#user-prompt-1)
- [Call 4 — Activity Generation](#call-4--activity-generation)
  - [System Prompt](#system-prompt-2)
  - [User Prompt](#user-prompt-2)
  - [Configuration](#configuration-microcoachNextStepOptionsrcutilconfigjson)
- [Call 5 — Activity Verification](#call-5--activity-verification)
  - [5a — Design Verification](#5a--design-verification)
  - [5b — Math Verification](#5b--math-verification)
- [Call 6 - Evaluate Outputs via 3rd Party Tool](#call-6--evaluate-outputs-via-3rd-party-tool)
- [Call 7 — Regenerate Outputs Based on Evaluation](#call-7---regenerate-outputs-based-on-evaluation)
  - [System Prompt](#system-prompt-3)
  - [User Prompt](#user-prompt-3)

---

## Call 1 — Learning Science Lookup

| | |
|---|---|
| **Lambda** | `microcoachGetLearningScience` |
| **Model** | N/A — queries the 3rd party learning science database via GraphQL, not an LLM |

No prompt. The function fetches structured data about a CCSS standard (prerequisites, downstream standards, learning components) and returns it as context for the other calls.

## Call 2 — Misconception Analysis

| | |
|---|---|
| **Lambda** | `microcoachLLMAnalysis` |
| **Model** | `gpt-5-mini` |
| **Called** | Once per session |

### System Prompt

```
You are an expert K-12 math instructional coach. Output exclusively valid JSON.
```

### User Prompt

```
You are an expert K-12 math instructional coach analyzing classroom assessment data.

### Writing Style Requirements
Apply these rules to every string you generate:
- **Titles**: 3-6 words. Plain noun phrase that names the specific error. No parentheticals or
  clarifications inside parentheses. Write the error directly: 'Did Not Flip the Second Fraction'
  — never 'Did Not Flip the Second Fraction (no reciprocal)'.
- **Descriptions**: 2-3 sentences maximum. Keep it concrete and specific. Do NOT start every
  sentence with 'Students' — vary the subject. Good openers: the error itself ('Slope and
  intercept get swapped...'), a conditional ('When reading y = mx + b, the two numbers...'), or
  the consequence ('The result is...'). One idea per sentence. No hedging words (often, typically,
  usually, tend to). Do not restate the same idea in different words. Write for a classroom
  teacher, not a researcher.
- **Success indicators**: Start each with an action verb. Describe observable student behavior
  only. 10 words max per indicator.

### Math Formatting Requirements
Always use Unicode. Never use LaTeX or caret/underscore ASCII notation. Specific rules:
- Exponents: x² x³ 10⁴ (never x^2 or x^3)
- Subscripts: x₁ x₂ xₙ (never x_1 or x_n)
- Fractions: use / inline (e.g. 1/2, 3/4) or a÷b form — never \frac
- Multiplication: × (never \times or *)
- Division: ÷ (never \div)
- Square root: √x (never \sqrt or sqrt())
- Inequalities: ≤ ≥ ≠ (never <=, >=, !=)
- Approximately equal: ≈ (never ~= or approx)
- Negative numbers: use Unicode minus − (U+2212), not a hyphen-minus -
- Pi: π (never "pi")
- Angle/theta: ∠ABC, θ (never "angle ABC" or "theta")
- Absolute value: |x| (pipe characters, never abs(x))

### Learning Science Data
[injected: prerequisite and downstream standard data from the 3rd party learning science database]

### Classroom
[injected: classroom name, grade, subject, cohort size, student list]

### Current Session (primary focus)
[injected: session label, topic, CCSS standards, assessment questions]

### Current PPQ Assessment
[injected: questions with correct answers, class % correct, wrong answer distributions,
confidence stats per question]

### Session History (prior sessions, oldest first)
[injected: prior session data, or "No prior sessions."]

---

### Tasks

**1. Synthesize** — Write a concise analysis of the current session connected to the learning
science progressions and components above.

**2. Key Findings** — List 3–5 bullet points about what the current session data reveals
(lowest-scoring questions, patterns in errors, notable student performance).

**3. Trends** — If session history exists, compare to prior sessions: which misconceptions are
recurring, which have improved, which are newly emerging.

**4. Misconceptions** — Identify ALL significant misconceptions evidenced by the assessment data:
- Ground each misconception in specific question numbers and performance rates
- evidence.source: cite specific question numbers (e.g. "PPQ Q3, Q5")
- successIndicators: 2–4 specific, observable student behaviors that demonstrate mastery

**Core Selection** — Set `isCore: true` on the single highest-leverage misconception using this
weighted model:

Composite Score = (Prevalence × 0.4) + (Conceptual Severity × 0.3) + (Prerequisite Leverage × 0.15) + (Forward Impact × 0.15)

Scoring guidance for each dimension (normalize each to 0–1):
- **Prevalence** (40% weight): % of students affected.
- **Conceptual Severity** (30% weight): 1.0 = structural conceptual misunderstanding (student has
  the wrong mental model of the math); 0.6 = mixed conceptual and procedural; 0.3 = procedural
  slip or execution error only. Conceptual errors should outrank procedural ones even at slightly
  lower prevalence.
- **Prerequisite Leverage** (15% weight): Does this misconception reveal a missing foundational
  skill? Does fixing it unblock multiple downstream standards? Higher if yes.
- **Forward Impact** (15% weight): Will this error severely interfere with upcoming must-master
  content or cascade across the next 2–3 standards? Higher if yes.

**Core eligibility**: The top-ranked misconception must meet AT LEAST ONE of:
- Prevalence ≥ 20% of students
- OR: Conceptual Severity ≥ 0.8 AND Forward Impact ≥ 0.7

**Tiebreakers**: Prefer conceptual over procedural errors; prefer broader downstream impact.

**Filter**: Exclude patterns affecting fewer than 20% of students UNLESS they meet the alternative
qualifier above. Exclude patterns that are clearly one-time careless mistakes with no repeatable
reasoning error.

### Confidence Signal Interpretation
PPQ confidence ratings (1–5 per student per question) are available when the PPQ assessment
includes a `confidenceStats` array. Use them as modifiers to the existing scoring dimensions —
not as a separate dimension.

Per-question confidence aggregates provided (when present):
- avgConfidenceCorrect: avg confidence of students who answered correctly
- avgConfidenceIncorrect: avg confidence of students who answered incorrectly
- highConfWrongPct: fraction of students with confidence ≥4 who answered wrong

How to apply them:

**Adjusting Conceptual Severity:**
- highConfWrongPct ≥ 0.25 on a question: students believe they understand but have the wrong
  mental model → strong structural misconception signal → raise conceptualSeverity toward 1.0
- highConfWrongPct < 0.10 with high error rate: students know they don't know → likely
  procedural/execution gap → conceptualSeverity stays lower (0.3–0.5)

**Adjusting effective Prevalence:**
- Low avgConfidenceCorrect (< 2.5) on a question: correct answers are likely guesses, not
  mastery. Discount that question's correct rate when estimating true prevalence of the gap.

**Tiebreakers with confidence:**
When two misconceptions have similar composite scores, prefer the one with higher highConfWrongPct
— it represents students who think they are right but aren't, making it both harder to
self-correct and more instructionally urgent.

**Secondary misconceptions**: Must exceed the minimum threshold, must be meaningfully distinct
from the core, and must represent a separate reasoning error. Set `isCore: false` on all
secondary misconceptions. Cap total at 4 misconceptions.

- frequency: "many" if >50% of class affected, "some" if 30–50%, "few" if <30%
- example: provide a concrete, representative student error
- occurrence: "recurring" ONLY if the same pattern appears in session history; otherwise "first"
- prerequisiteGapCodes: ONLY codes where a gap in that earlier skill would DIRECTLY cause this
  specific error pattern
- impactedObjectiveCodes: ONLY codes that this specific misconception would DIRECTLY threaten

Return JSON matching the schema.
```

### Configuration (`microcoachLLMAnalysis/src/util/config.json`)

```json
{
  "writingStyle": {
    "titles": "3-6 words. Plain noun phrase that names the specific error. No parentheticals.",
    "descriptions": "2-3 sentences maximum. Concrete and specific. No hedging words (often, typically, usually, tend to). Write for a classroom teacher, not a researcher.",
    "instructionalMoves": "Short, scannable chunks. Plain conversational language. Active voice. Each instruction is one action.",
    "successIndicators": "Start each with an action verb. Observable student behavior only. 10 words max per indicator."
  },
  "analysis": {
    "model": "gpt-5-mini",
    "keyFindingsCount": { "min": 3, "max": 5 },
    "successIndicatorsPerMisconception": { "min": 2, "max": 4 },
    "frequencyThresholds": {
      "manyPercent": 50,
      "somePercent": 30
    },
    "misconceptionScoring": {
      "prevalenceWeight": 0.4,
      "conceptualSeverityWeight": 0.3,
      "prerequisiteLeverageWeight": 0.15,
      "forwardImpactWeight": 0.15,
      "conceptualSeverityScale": "1.0 = structural conceptual misunderstanding; 0.6 = mixed conceptual and procedural; 0.3 = procedural/execution error only"
    },
    "coreSelection": {
      "minimumPrevalencePercent": 20,
      "alternativeQualifier": {
        "minConceptualSeverity": 0.8,
        "minForwardImpact": 0.7
      },
      "maxMisconceptions": 4,
      "secondaryMustBeMeaningfullyDistinct": true,
      "tiebreakers": ["prefer_conceptual_over_procedural", "prefer_broader_downstream_impact"]
    },
    "futureScoringSignals": {
      "confidenceScoring": {
        "highConfWrongThreshold": 0.25,
        "highConfidenceMinRating": 4,
        "lowConfidenceMaxRating": 2,
        "lowAvgConfidenceCorrectThreshold": 2.5,
        "conceptualSeverityBoost": "raise toward 1.0 when highConfWrongPct >= 0.25",
        "prevalenceAdjustment": "discount correct rate when avgConfidenceCorrect < 2.5"
      }
    }
  }
}
```

## Call 3 — Activity Planning

| | |
|---|---|
| **Lambda** | `microcoachNextStepOption` (planning mode) |
| **Model** | `gpt-4o-mini` |
| **Called** | Once per session, covers all misconceptions |

### System Prompt

```
You are an instructional design planner. Return only valid JSON.
```

### User Prompt

```
You are an instructional design planner for a middle school math coaching tool.

A teacher will see activities for [N] misconception(s) in a single session.
Grade: [grade] | Subject: [subject] | Class size: [cohortSize]

Your job: assign a diverse set of activity structures across all misconceptions so that no two
misconceptions use the same structure, and the overall session feels varied and pedagogically rich.

Each misconception needs two structure assignments — one for a whole_class activity and one for a
split_class activity. The two structures for a single misconception must also differ from each other.

### Example Structures (for inspiration — you are not limited to this list)
- Incorrect Worked Example Analysis: Students examine a complete incorrect solution step-by-step,
  identify exactly where the reasoning goes wrong, and justify a correction.
- Compare / Debate / Evaluate Strategies: Students evaluate two or more solution methods to
  determine which is correct or more efficient.
- Favorite No: Analyze a real or hypothetical student error (anonymous): identify what the student
  understood, name the misconception, and explain the correct reasoning.
- Math Hospital / Diagnose & Repair: Students 'treat' an incorrect solution: identify the error,
  propose a correction, and explain why it works.
- Predict Misconceptions / Error Forecasting: Students anticipate where errors are likely to occur
  in a problem before solving, then discuss strategies to prevent them.
- Strategy Construction / Corrective Pathway: After analyzing errors, students generate a correct
  solution pathway from scratch, articulating each step.
- Multiple Entry Points / Representations: Students engage with the misconception through visual,
  symbolic, or verbal representations.

Feel free to name structures not on this list if they better fit a misconception. What matters is:
1. Structures are diverse across all misconceptions in the session
2. Each misconception's whole_class and split_class structures differ from each other
3. The structure fits the nature of the misconception

### Misconceptions
[injected: numbered list of misconception titles and descriptions]

Return a JSON array with one entry per misconception, in the same order:
[
  { "misconceptionTitle": "...", "whole_class": "structure name", "split_class": "structure name" },
  ...
]

Return only the JSON array, no explanation.
```

## Call 4 — Activity Generation

| | |
|---|---|
| **Lambda** | `microcoachNextStepOption` (generation mode) |
| **Model** | `gpt-5-mini` |
| **Called** | Twice per misconception — once for whole class, once for split class |

### System Prompt

```
You are an expert K-12 math instructional coach. Output exclusively valid JSON.
```

### User Prompt

```
You are an expert K-12 math instructional coach designing a targeted intervention activity for
early-career middle school teachers.

### Writing Style Requirements
Apply these rules to every string you generate:
- **Instructional moves and steps**: Write in short, scannable chunks. Use plain conversational
  language — imagine a teacher reading this quickly between classes. Break steps into separate
  sentences. Avoid dense paragraphs. No academic or clinical language. Active voice. Each
  instruction should be one action.
- **Descriptions**: 2-3 sentences maximum. Keep it concrete and specific. No hedging words.

### RightOn Design Principles
Every activity MUST explicitly follow these principles:

1. **Misconception-driven**: The activity must directly address the identified cognitive error —
   not provide generic practice on the standard.
2. **Error-first instruction**: Students must encounter and analyze incorrect reasoning before
   seeing the correct method.
3. **Connection to student responses**: The activity must reference or build on the specific error
   patterns observed in the class data (e.g. the core misconception, or a 'Favorite No' the
   teacher could highlight).

### Activity Structure
Each activity must have a clearly named structure. The following are examples of strong structures
— you may use one of these or design a different structure that fits the misconception and format.
Whatever structure you choose, it must be meaningfully different from any other activity generated
for this misconception:

1. **Incorrect Worked Example Analysis**: Students examine a complete incorrect solution
   step-by-step, identify exactly where the reasoning goes wrong, and justify a correction.
2. **Compare / Debate / Evaluate Strategies**: Students evaluate two or more solution methods to
   determine which is correct or more efficient.
3. **Favorite No**: Analyze a real or hypothetical student error (anonymous): identify what the
   student understood, name the misconception, and explain the correct reasoning.
4. **Math Hospital / Diagnose & Repair**: Students 'treat' an incorrect solution: identify the
   error, propose a correction, and explain why it works.
5. **Predict Misconceptions / Error Forecasting**: Students anticipate where errors are likely to
   occur in a problem before solving, then discuss strategies to prevent them.
6. **Strategy Construction / Corrective Pathway**: After analyzing errors, students generate a
   correct solution pathway from scratch, articulating each step.
7. **Multiple Entry Points / Representations**: Students engage with the misconception through
   visual, symbolic, or verbal representations.

[If a required structure was assigned by the planning call:]
**Required structure for this activity: "[structure name]"**
A planning step reviewed all misconceptions in this session and assigned this structure to ensure
the session feels varied and pedagogically rich. You MUST use this structure. Do not substitute a
more familiar structure simply because it feels easier to generate.

### Classroom Feasibility
This activity will be used in a live middle school classroom by an early-career teacher. It must:
- Require minimal setup — activity should be implementable within 30–60 seconds of classroom transition.
- Use simple, familiar instructional routines that early-career teachers can execute without
  extensive prep.
- Avoid complex classroom logistics: no multiple rounds of regrouping, no complicated grouping
  structures, no detailed classroom management procedures.
- Focus on instructional moves rather than logistics — describe what the teacher says and does,
  not how to move furniture.

### UDL-Informed Instruction
Provide multiple entry points for participation:
- Visual representations: specify exactly what the teacher should draw or write on the board.
- Discussion prompts: include 2–3 example questions the teacher can ask to surface student reasoning.
- Comparison of strategies: include 2–3 solution strategies or reasoning approaches students can compare.
- Incorrect solution analysis: activities should include 2–3 incorrect worked examples that
  illustrate the misconception.

### Distinctness Requirement
1. Each activity generated for a misconception must use a different activityStructure.
2. Activities must differ meaningfully in at least one of: instructional approach, activity
   structure, strategy tag, or representation/explanation strategy.
3. Do not rephrase the same activity with minor wording changes.
4. Do not generate the same structure in two different formats.

[If a previous activity was already generated for this misconception:]
### Already Generated for This Misconception — You Must Be Genuinely Different
[injected: title, format, structure, strategy tag, targets, instructional move, summary of
existing activity]

Your activity MUST differ meaningfully in at least one of these four dimensions:
1. **Instructional approach**
2. **Activity structure** — must be a different named structure
3. **Strategy tag** — must be a different tag
4. **Representation or explanation strategy**

### Math Formatting Requirements
Always use Unicode. Never use LaTeX or caret/underscore ASCII notation.
[same rules as Call 2]

[If reference examples exist:]
### Reference Activity Examples
The following are real next step lessons used in similar classrooms. Study their structure, depth,
and problem design — your output should match this level of quality.
[injected: formatted examples from database]

[If learning science data available:]
[injected: prerequisite and downstream standards context]

### Misconception to Address

**Title**: [misconception title]
**Cognitive Error**: [misconception description]
**Frequency**: [frequency] students affected
**Most Common Error**: [most common error if available]
**Student Thinking Pattern**: [thinking pattern if available]
**Success Indicators** (what mastery looks like):
  - [indicator 1]
  - [indicator 2]

### Classroom Context
Grade: [grade] | Subject: [subject] | Class size: [cohortSize]

---

### Your Task

Generate ONE classroom-ready next step activity that directly addresses the cognitive error above.

[injected: format-specific requirements — either Whole Class or Split Class]

The activity MUST:
- Target the **specific** cognitive error pattern identified in the misconception
- Connect to the prerequisite knowledge gaps and downstream standards from the learning science database
- Use format: **"[whole_class or split_class]"** — do not use any other format
- Be completable in <= 30 minutes (target: 30 minutes)

Requirements for each field:
- **title**: Short, action-oriented title only. Do NOT append the format name or any label.
- **activityStructure**: The named structure you chose.
- **summary**: 1-2 sentences; what the activity is and why it targets this error
- **targets**: The specific skill this activity builds, in plain skill language
- **instructionalMove**: What the teacher concretely does — begin with a verb, 2–4 sentences,
  must reference the error pattern and name the activity structure being used
- **strategyTag**: Must be exactly one of: "Make Structure Visible", "Guided Error Analysis",
  "Contrast Correct vs Incorrect", "Use Concrete Representation", "Targeted Practice",
  "Peer Explanation", "Whole-Class Reset"
- **durationMinutes**: Choose a value within one of these buckets: 10–15 min, 15–20 min,
  20–25 min, 25–30 min
- **aiReasoning**: Explain specifically WHY this activity structure and format targets this
  cognitive error
- **tabs.overview.whatStudentsDo**: 2–4 bullets. Each bullet: a short bold action label + 1-2
  sentences.
- **tabs.overview.whatYouDo**: 2–4 bullets. Same format.
- **tabs.activitySteps**: setup (2–3 steps), concrete math problem, 4–6 core activity steps,
  2–3 discussion questions that surface and resolve the error
- **tabs.activitySteps.incorrectWorkedExample1/2/3**: Three separate required fields, one
  incorrect worked example each. Every field must be populated. Each must:
  - Show a complete problem and the full incorrect student work step-by-step
  - Reflect the specific misconception error pattern
  - Use grade-appropriate language for middle school
  - Be self-contained — immediately usable on a board or slide

**Critical rules for incorrect worked examples:**
1. Each example contains exactly ONE intentional error: the specific misconception step. All other
   arithmetic and setup must be mathematically correct.
2. Trace the incorrect reasoning honestly: after the misconception step, continue computing
   correctly from that wrong intermediate value.
3. Never introduce arithmetic slippage in steps that are not the misconception itself.
4. Self-check each example: would a student who understands all the math but makes only this one
   specific conceptual error produce exactly this work? If not, fix the surrounding arithmetic.
5. The error MUST produce a wrong final answer. If the problem you chose happens to produce the
   correct answer despite the misconception error, choose a different problem.

**Few-shot examples — study the difference between CORRECT and INCORRECT example design:**

Misconception: Student multiplies fractions without flipping the divisor (no keep-change-flip)
✓ CORRECT — only the misconception step has an error; all arithmetic from that point is correct
  Problem: 3/4 ÷ 2/5
  Incorrect work: 3/4 ÷ 2/5 = 3/4 × 2/5  ← does not flip 2/5 to 5/2 = 6/20 = 3/10
✗ INCORRECT — introduces unintentional arithmetic error outside the misconception step
  Problem: 3/4 ÷ 2/5
  Incorrect work: 3/4 ÷ 2/5 = 3/4 × 2/5 = 6/20 = 2/5  ✗ wrong simplification; 6/20 = 3/10, not 2/5

Misconception: Student swaps slope and y-intercept when reading y = mx + b
✓ CORRECT — only the swap step is wrong; everything else follows correctly from it
  Problem: Find the slope and y-intercept of y = 3x + 5.
  Incorrect work: Slope = 5, y-intercept = 3  ← swaps m and b
  The line rises 5 for every 1 right, and crosses the y-axis at (0, 3).
✗ INCORRECT — adds a second unrelated error after the swap
  Problem: Find the slope and y-intercept of y = 3x + 5.
  Incorrect work: Slope = 5, y-intercept = 3  ← swaps m and b
  The line rises 5 for every 2 right  ✗ wrong — slope of 5 means 5 per 1 unit, not per 2

- **tabs.studentGroupings**: 2–3 groups differentiated by misconception severity

Return JSON matching the schema.
```

### Configuration (`microcoachNextStepOption/src/util/config.json`)

```json
{
  "nextStepOption": {
    "model": "gpt-5-mini",
    "formatsToGenerate": ["whole_class", "split_class"],
    "maxDurationMinutes": 30,
    "activitySteps": { "min": 4, "max": 6 },
    "setupSteps": { "min": 2, "max": 3 },
    "discussionQuestions": { "min": 2, "max": 3 },
    "studentGroups": { "min": 2, "max": 3 },
    "allowedDurationBuckets": [
      { "label": "10–15 min", "min": 10, "max": 15 },
      { "label": "15–20 min", "min": 15, "max": 20 },
      { "label": "20–25 min", "min": 20, "max": 25 },
      { "label": "25–30 min", "min": 25, "max": 30 }
    ],
    "designPrinciples": [
      "Misconception-driven: The activity must directly address the identified cognitive error — not provide generic practice on the standard.",
      "Error-first instruction: Students must encounter and analyze incorrect reasoning before seeing the correct method.",
      "Connection to student responses: The activity must reference or build on the specific error patterns observed in the class data."
    ],
    "activityStructures": [
      { "name": "Incorrect Worked Example Analysis", "description": "Students examine a complete incorrect solution step-by-step, identify exactly where the reasoning goes wrong, and justify a correction." },
      { "name": "Compare / Debate / Evaluate Strategies", "description": "Students evaluate two or more solution methods to determine which is correct or more efficient." },
      { "name": "Favorite No", "description": "Analyze a real or hypothetical student error (anonymous): identify what the student understood, name the misconception, and explain the correct reasoning." },
      { "name": "Math Hospital / Diagnose & Repair", "description": "Students 'treat' an incorrect solution: identify the error, propose a correction, and explain why it works." },
      { "name": "Predict Misconceptions / Error Forecasting", "description": "Students anticipate where errors are likely to occur in a problem before solving, then discuss strategies to prevent them." },
      { "name": "Strategy Construction / Corrective Pathway", "description": "After analyzing errors, students generate a correct solution pathway from scratch, articulating each step." },
      { "name": "Multiple Entry Points / Representations", "description": "Students engage with the misconception through visual, symbolic, or verbal representations." }
    ],
    "distinctnessRules": [
      "Each activity generated for a misconception must use a different activityStructure.",
      "Activities must differ meaningfully in at least one of: instructional approach, activity structure, strategy tag, or representation/explanation strategy.",
      "Do not rephrase the same activity with minor wording changes.",
      "Do not generate the same structure in two different formats."
    ],
    "classroomFeasibility": [
      "Require minimal setup — activity should be implementable within 30–60 seconds of classroom transition.",
      "Use simple, familiar instructional routines that early-career teachers can execute without extensive prep.",
      "Avoid complex classroom logistics: no multiple rounds of regrouping, no complicated grouping structures.",
      "Focus on instructional moves rather than logistics."
    ],
    "formatConstraints": {
      "wholeClass": "All students engage in the same activity led by the teacher. May include turn-and-talk, but must remain primarily teacher-led whole-class instruction.",
      "splitClass": "The class is divided into exactly TWO groups based on a response pattern or misconception. Avoid creating 3 or more groups, regrouping within groups, or ability-based pairings."
    },
    "udlRequirements": [
      "Visual representations: specify exactly what the teacher should draw or write on the board.",
      "Discussion prompts: include 2–3 example questions the teacher can ask.",
      "Comparison of strategies: include 2–3 solution strategies students can compare.",
      "Incorrect solution analysis: include 2–3 incorrect worked examples."
    ],
    "incorrectWorkedExamplesCount": 3,
    "incorrectWorkedExampleRules": [
      "Each example contains exactly ONE intentional error: the specific misconception step. All other arithmetic must be correct.",
      "Trace the incorrect reasoning honestly: after the misconception step, continue computing correctly from that wrong intermediate value.",
      "Never introduce arithmetic slippage in steps that are not the misconception itself.",
      "Self-check: would a student making only this one conceptual error produce exactly this work? If not, fix the surrounding arithmetic.",
      "The error MUST produce a wrong final answer. If not, choose a different problem."
    ],
    "strategyTags": [
      { "name": "Make Structure Visible", "whenToUse": "Structural conceptual misunderstanding — expose the underlying math structure explicitly" },
      { "name": "Guided Error Analysis", "whenToUse": "Rule confusion — examine and correct a worked example containing the target error" },
      { "name": "Contrast Correct vs Incorrect", "whenToUse": "Overgeneralization — compare a correct and incorrect example side-by-side" },
      { "name": "Use Concrete Representation", "whenToUse": "Conceptual gap — use manipulatives or visual models to ground abstract reasoning" },
      { "name": "Targeted Practice", "whenToUse": "Partial procedural fluency — focused repetition on the specific error pattern" },
      { "name": "Peer Explanation", "whenToUse": "Solidifying understanding — students articulate reasoning to each other" },
      { "name": "Whole-Class Reset", "whenToUse": "Whole-class misunderstanding — reteach from a different angle for the full class" }
    ],
    "planner": {
      "model": "gpt-4o-mini"
    },
    "validator": {
      "model": "o3-mini",
      "systemPrompt": "You are a math accuracy reviewer. Output only valid JSON."
    }
  }
}
```

## Call 5 — Activity Verification

| | |
|---|---|
| **Lambda** | `microcoachLLMVerify` |
| **Called** | Once per activity — two checks run in parallel |

> Two independent checks run on every generated activity: one evaluates pedagogical design, one checks math accuracy. Both must pass.

### 5a — Design Verification

| | |
|---|---|
| **Model** | `gpt-4o-mini` |

**System Prompt:**
```
You are a curriculum quality reviewer. Return only valid JSON.
```

**User Prompt:**
```
### Design Principles to Evaluate Against

1. **Misconception-driven**: The activity must directly address the identified cognitive error —
   not provide generic practice on the standard.
2. **Error-first instruction**: Students must encounter and analyze incorrect reasoning before
   seeing the correct method.
3. **Connection to student responses**: The activity must reference or build on the specific error
   patterns observed in the class data.

### Misconception

Title: [misconception title]
Description: [misconception description]
Most common error: [most common error]
Student thinking pattern: [thinking pattern]

### Activity

Title: [activity title]

Core activity steps:
[injected: numbered list of core steps]

Overview:
What students do:
  • [bullet]: [detail]
What teacher does:
  • [bullet]: [detail]

---

Return a JSON object with exactly these keys:
{
  "misconception_driven": true|false,
  "misconception_driven_details": "explain only if false",
  "error_first": true|false,
  "error_first_details": "explain only if false",
  "class_data_connection": true|false,
  "class_data_connection_details": "explain only if false"
}

Rules:
- misconception_driven: Does the activity directly target the identified cognitive error (not
  generic practice)?
- error_first: Do students encounter and analyze incorrect reasoning BEFORE seeing the correct method?
- class_data_connection: Does the activity reference or build on the specific error patterns from
  the class data?
```

### 5b — Math Verification

| | |
|---|---|
| **Model** | `o3-mini` |

**System Prompt:**
```
You are a math accuracy reviewer. Return only valid JSON.
```

**User Prompt:**
```
### Activity

Title: [activity title]
Central problem: [the core student-facing math problem]

Incorrect worked examples:
  Example 1: [problem]
    Incorrect work: [step-by-step incorrect work]
  Example 2: [problem]
    Incorrect work: [step-by-step incorrect work]
  Example 3: [problem]
    Incorrect work: [step-by-step incorrect work]

---

Return a JSON object with exactly these keys:
{
  "problem_math_correct": true|false,
  "problem_math_correct_details": "explain only if false, show the error",
  "worked_examples_show_misconception": true|false,
  "worked_examples_show_misconception_details": "explain only if false",
  "worked_examples_math_valid": true|false,
  "worked_examples_math_valid_details": "explain only if false, show each error",
  "worked_examples_not_accidentally_correct": true|false,
  "worked_examples_not_accidentally_correct_details": "for each failing example: state the
    problem, the correct final answer, and the incorrect path's final answer"
}

Rules:
- problem_math_correct: Is the central problem mathematically correct?
- worked_examples_show_misconception: Do the incorrect worked examples demonstrate the target
  misconception error?
- worked_examples_math_valid: Each incorrect worked example is DESIGNED to contain exactly one
  intentional error — the misconception step. That intentional error is expected and correct by
  design. Return true unless you find UNINTENTIONAL arithmetic mistakes in the surrounding steps.
  The presence of intentional misconception errors must NOT cause a false failure here.
- worked_examples_not_accidentally_correct: For each incorrect worked example, solve the problem
  correctly to find the true final answer, then trace the incorrectWork path step-by-step to find
  its final answer. Return false if ANY example's incorrect path arrives at the SAME final answer
  as the correct solution — this makes the error appear consequence-free and defeats the
  activity's pedagogical purpose.
```

### Configuration (`microcoachLLMVerify/src/util/config.json`)

```json
{
  "llmVerify": {
    "designModel": "gpt-4o-mini",
    "mathModel": "o3-mini"
  }
}
```

## Call 6 — Evaluate Outputs via 3rd Party Tool

| | |
|---|---|
| **Lambda** | `microcoachInitialEvaluator` |
| **Model** | N/A — queries the 3rd party evaluation tool database via GraphQL, not an LLM |

No prompt. The function passes all classroom-facing outputs to a 3rd party tool to evaluate text complexity and ensure that it is aligned with the appropriate classroom setting. Returns verbose, structured output that is used for regeneration, as needed. 

## Call 7 - Regenerate Outputs Based on Evaluation

| | |
|---|---|
| **Lambda** | `microcoachRegenEvaluator` |
| **Model** | `gpt-4o` |
| **Called** | If the evaluator call in step 6 fails, and then if the subsequent regeneration fails |

### System Prompt

```
You are an expert K-12 math education content writer.
```

### User Prompt

```
An external evaluator scored math education discussion questions outside the target grade level.

Your task is to rewrite the discussion questions so they score at the target grade band. The worked examples for this misconception are intentionally kept as-is — only rewrite the discussion questions.

[BEGIN EVALUATOR ANALYSIS]
Content was scored at grade band: ${prevScore}
Target grade band: ${targetBand} (grade ${grade})

Evaluator reasoning and feedback:
${prevReasoning}
[END EVALUATOR ANALYSIS]

[BEGIN EVALUATOR RUBRIC — this is the exact rubric the evaluator uses to score your output]
${EVALUATOR_RUBRIC}
[END EVALUATOR RUBRIC]

Misconception being addressed: "${misconception}"
Activity format: ${format}

Rules for discussion questions:
- Surface and resolve the specific misconception error pattern
- Use vocabulary and sentence structure appropriate for grade ${grade} — prefer everyday language over academic/subject-specific terms where possible
- Be open-ended enough to generate classroom discussion
- A student at grade ${grade} should be able to understand and engage with the question without scaffolding
- You MUST return exactly ${numQuestions} discussion questions

--- DISCUSSION QUESTIONS TO REWRITE (${numQuestions}) ---
${existingQuestions}
```

