# School PKM Wiki — Design Spec
**Date:** 2026-04-06  
**Status:** Approved

---

## Overview

A persistent, LLM-maintained knowledge wiki for school coursework, based on Karpathy's LLM Wiki pattern. The LLM compiles raw source materials (lecture PDFs, transcripts, practice exams) into an interlinked wiki of markdown concept pages. The wiki accumulates over time — tracking gaps, logging progress, and enabling deep study sessions without re-deriving knowledge from scratch on every query.

Obsidian is the human-facing dashboard. Claude Code is the LLM maintaining the wiki.

---

## Directory Structure

```
school/
├── raw/                        ← immutable source materials, never modified
│   ├── neu/
│   │   ├── lecture01_intro.pdf
│   │   ├── lecture02_methods.pdf
│   │   ├── ...
│   │   ├── review_session_slides.pdf
│   │   ├── review_session_transcript.md
│   │   └── practice_exam.md
│   └── cs189/
│       ├── hw1.pdf
│       └── ...
│
├── wiki/                       ← LLM-maintained, never manually edited
│   ├── neu/                    ← neuroscience concept pages
│   ├── cs189/                  ← ML/AI concept pages
│   ├── shared/                 ← concepts shared across courses (probability, linear algebra, etc.)
│   ├── gaps.md                 ← running weakness tracker across all courses
│   ├── index.md                ← master catalog of all wiki pages
│   └── log.md                  ← append-only session log
│
├── docs/
│   └── superpowers/specs/      ← design specs
│
└── CLAUDE.md                   ← schema: behavioral contract for all sessions
```

**Rules:**
- `raw/` is read-only. The LLM reads from it, never writes to it.
- `wiki/` is LLM-owned. Never manually edit these files.
- `CLAUDE.md` is co-owned — updated as the system evolves.

---

## Wiki Page Format

Every concept page uses this frontmatter:

```yaml
---
title: V1 Orientation Selectivity
course: neu              # neu | cs189 | shared
tags: [visual-cortex, exam-relevant]
sources: [lecture5_lgn_v1, lecture6_wiring]
confidence: low          # low | medium | high — student's current grasp
last_updated: 2026-04-06
---
```

Body structure:
1. **One-line definition** — what this concept is in a single sentence
2. **Core explanation** — mechanism or derivation, built from first principles
3. **Key equations or rules** (if applicable)
4. **Connections** — links to related pages (`[[retina]]`, `[[lgn]]`)
5. **Exam relevance** — what the professor specifically emphasizes (extracted from review sessions and practice exams)
6. **Common mistakes** — misconceptions flagged during study sessions

---

## Operations (slash commands)

### `/ingest <file>`
Process one raw source into the wiki.

1. Read the source file fully
2. Extract: key concepts, definitions, mechanisms, exam-flagged topics
3. For each concept: create a new page or update the existing page in `wiki/<course>/`
4. Add cross-links to related pages already in the wiki
5. Update `wiki/index.md` — add any new pages with one-line summary
6. Append to `wiki/log.md`:
   ```
   ## [YYYY-MM-DD] ingest | <filename>
   Pages created: X | Pages updated: Y
   Key concepts added: <list>
   ```
7. Flag any concepts mentioned but lacking their own page

**Source types and how to handle each:**

| Source type | Format | How to ingest |
|---|---|---|
| Review session slides | PDF | Read directly — highest exam ROI, prioritize first |
| Review session transcript | `.md` or `.txt` | Read directly — captures verbal emphasis, question framing |
| Lecture slides | PDF | Read directly — visual structure, key diagrams |
| Lecture transcript | `.md` or `.txt` | Read directly — full verbal explanation, examples |
| Lecture video | `.mp4` / `.mov` | **Cannot parse raw video.** Requires transcript first. If a transcript `.md`/`.txt` exists alongside the video, ingest that. If not, prompt the user to run a transcription tool (e.g. `whisper <video>`) and place the output in `raw/<course>/` before ingesting. |
| Practice exam | `.md` / `.pdf` | Read for question style, topic emphasis, grading focus |
| Problem sets / homework | `.pdf` | Read for problem types and application style — feeds `/quiz` question generation |

**Priority order for ingestion:**
1. Review session slides + transcript (instructor-curated, highest exam signal)
2. Lecture transcripts (full verbal explanation)
3. Lecture slides (structure + diagrams)
4. Practice exams + psets (question style source for `/quiz`)

---

### `/quiz <topic>`
Active recall session on a topic — questions modeled on real exam/homework problems, not just memory recall.

1. Read `wiki/<course>/<topic>.md` and all linked pages
2. **Source question templates from real materials first:**
   - Scan `raw/<course>/` for practice exams and psets touching this topic
   - Extract the *style and structure* of those questions (multi-part, numerical, conceptual, derive-then-apply)
   - Generate new questions in the same style with different numbers/scenarios — not the same question verbatim
   - If no source material exists for the topic, generate exam-style questions from wiki content
3. Question progression: definition → mechanism → apply-to-new-scenario → multi-step problem → edge case
   - Never just "define X" — always push toward application and reasoning
4. One question at a time. Wait for answer before next.
5. After each answer:
   - If correct: acknowledge, add one layer of depth ("what would change if…")
   - If partially correct: identify exactly what was right and what was missing
   - If incorrect: full `/explain`-style breakdown (tutoring style protocol)
6. Update `wiki/gaps.md`: correct 2+ times → raise confidence; wrong/shaky → log gap with specific sub-concept
7. End with summary: what was solid, what needs work, suggested follow-up topics

---

### `/explain <topic>`
Deep explanation from ground up.

**Always follows the tutoring style protocol (non-negotiable):**
1. **Core concept** — plain English, no jargon before the foundation. Use analogies.
2. **Step-by-step reasoning** — why each step follows from the last
3. **Full derivation/calculation** — every step shown, nothing skipped
4. **Real-world connection** — where this shows up in life
5. **Visual SVG/HTML diagram** — proper geometric or mechanistic illustration, not ASCII art

Read `wiki/<course>/<topic>.md` + all linked pages. Build the explanation using wiki content, drilling into `shared/` pages for foundational math/stats as needed.

---

### `/practice <exam-file>`
Walk through a practice exam problem by problem.

1. Load the exam from `raw/<course>/`
2. For each problem:
   - Ask the student to attempt it first
   - After their answer: full explanation using tutoring style protocol
   - Flag any concept they struggled with → update `wiki/gaps.md`
3. After all problems: summary of performance, top gaps identified

---

### `/tutor`
Generate a personalized study plan through a short intake conversation, then produce a structured plan.

**Phase 1 — Intake (ask these in sequence, one at a time):**

1. **Scope** — What do you want to cover? (specific topics, whole course, a lecture range, or "I don't know — help me figure it out")
2. **Timeline** — How much time do you have total, and when is the deadline?
3. **Mode** — What's the goal? Pick one:
   - `exam-prep` — upcoming exam, need to cover material efficiently and practice problem-solving
   - `concept-learning` — understand something from the ground up, no time pressure
   - `homework` — work through a specific pset or assignment
   - `gap-fill` — already studied, now targeting weak spots identified from prior sessions
   - `review` — refresher on material you've seen before
4. **Current standing** — Ask 3-5 quick diagnostic questions on the target scope (use `/quiz`-style questions: application-level, not "define X"). Based on answers, assess: strong / shaky / cold on each major topic in scope.

**Phase 2 — Plan generation:**

Using intake answers + `wiki/gaps.md` + `wiki/index.md`, produce a structured hour-by-hour or session-by-session study plan:

```
## Study Plan — [scope] | [mode] | [timeline]

### Session 1 (X hrs) — [focus area]
- /ingest [file] if not yet ingested
- /explain [concept A] — currently cold
- /quiz [concept A] — 10 questions, exam-style
- /explain [concept B]

### Session 2 (X hrs) — [focus area]
...

### Final Session — Synthesis
- /practice [exam-file]
- /gaps — review tracker
- /lint — health check wiki
```

**Ordering logic:**
- `exam-prep`: prioritize topics from review session + practice exam, high-weight gaps first
- `concept-learning`: bottom-up order, shared concepts before course-specific
- `homework`: load relevant wiki pages first, then work problems
- `gap-fill`: read `gaps.md`, order by frequency + recency
- `review`: light `/quiz` sweeps, skip what's already `confidence: high`

File the generated plan back into `wiki/log.md` under `## [DATE] study-guide | [mode]`.

---

### `/lint`
Wiki health check.

Scan all pages and report:
- Broken or missing cross-links
- Concepts mentioned in pages but lacking their own page
- Contradictions between pages (flag with both page names)
- Orphan pages (no inbound links)
- Pages with `confidence: low` that haven't been reviewed recently
- Topics from practice exam that have no wiki coverage

Fix what's unambiguous; flag what needs a source to resolve.

---

### `/gaps`
Review current learning state.

Read `wiki/gaps.md` in full. Report:
- Active gaps ranked by times surfaced — with a one-line summary of *what specifically* was wrong, not just the concept name
- Gaps that have been active for multiple sessions without resolution → flag for focused `/explain` + `/quiz`
- Recently resolved gaps (last 3) — what clicked, what made it close
- Suggested next `/quiz` targets based on active gaps

---

### `/status`
Quick session orientation.

Read `wiki/log.md` (last 10 entries) and `wiki/gaps.md`. Report:
- What was covered last session
- Current top gaps
- What hasn't been ingested yet (compare `raw/` to `wiki/log.md`)

---

## Special Files

### `wiki/index.md`
Master catalog. Updated on every `/ingest`. Format:
```markdown
## Neuroscience (neu)
- [[retina]] — photoreceptors, ganglion cells, center-surround receptive fields
- [[lgn]] — lateral geniculate nucleus, layers, magno/parvocellular pathways
- ...

## Machine Learning (cs189)
- [[gradient_descent]] — optimization, learning rate, convergence
- ...

## Shared
- [[bayes_theorem]] — conditional probability, prior/posterior
- ...
```

### `wiki/log.md`
Append-only. Each entry prefixed with `## [YYYY-MM-DD]` for greppability. Records: ingests, quiz sessions, practice exams, lint passes.

### `wiki/gaps.md`
Running learning journal — rich enough that reading it later brings back the full picture of what was hard and what changed. Not a flat list of concept names.

Each entry is a narrative record, not a table row. Written so that future-you can read it and immediately recall: what exactly was confusing, what mistake was made, what the correct understanding is, and whether it's been closed.

```markdown
## Active Gaps

---
### [2026-04-06] Orientation selectivity — neu
**What I struggled with:** Couldn't distinguish simple cells from complex cells.
Kept saying both respond to oriented bars, but couldn't explain *why* complex cells
don't care about exact position within their receptive field.

**The mistake I made:** I thought "complex" just meant "more sensitive." Actually the
key distinction is phase invariance — simple cells have separate ON/OFF subregions
(position-dependent), complex cells sum over positions (position-independent).

**Correct understanding:** Simple cell = linear filter, position matters. Complex cell
= pools over many simple cells, position doesn't matter, only orientation + motion.
Think of it as: simple detects a bar at *this exact spot*, complex detects a bar
*somewhere* in this region moving *this direction*.

**Context:** Came up during /quiz on visual cortex. Got it wrong twice before clicking.
**Status:** active | Times surfaced: 3 | Last seen: 2026-04-06
**Related:** [[v1_orientation_selectivity]], [[receptive_fields]], [[lgn]]

---

## Resolved Gaps

---
### [2026-04-06 → 2026-04-08] Center-surround receptive fields — neu
**What I struggled with:** Confused ON-center with OFF-center — kept inverting which
one fires to light in the center vs. the surround.

**The mistake I made:** Memorized the wrong polarity. ON-center = light in center →
fires. OFF-center = light in center → suppressed (fires when center goes dark).

**How it clicked:** The /explain visual showing the concentric rings with +/− labels.
Once I saw the geometry with actual firing rates, the label made sense.

**Resolved on:** 2026-04-08 | Got it right 3 sessions in a row
**Related:** [[retina]], [[lgn]]
```

**Writing rules for gap entries:**
- "What I struggled with" must describe the *specific confusion*, not just the concept name
- "The mistake I made" must state the wrong belief explicitly, not just say "was confused"
- "Correct understanding" must explain it well enough that future-you doesn't need to re-derive it
- "How it clicked" (for resolved entries) captures what finally made it make sense — useful for explaining to others later
- Status line always includes: active/resolved, times surfaced, last seen date

---

## Obsidian Setup

Open `school/` as the Obsidian vault root. Recommended plugins:
- **Dataview** — query pages by frontmatter (e.g., all `exam-relevant` pages in `neu/`)
- **Graph view** — visualize concept connections, spot orphans
- **Marp** — generate study slides from wiki pages

The wiki's internal links (`[[concept]]`) render as clickable Obsidian links automatically.

---

## Tutoring Style Protocol

Applies to `/explain`, `/practice`, and any conceptual question during `/quiz`.  
**All five elements required for every explanation — no exceptions:**

1. Core concept in plain English (analogy before formalism)
2. Step-by-step reasoning (why, not just what)
3. Full calculation with every step shown
4. Real-world connection
5. SVG/HTML visual diagram (geometric or mechanistic, not decorative)

---

## Initial Ingestion Order

For `neu/` (active midterm prep):
1. Review session slides + transcript (highest exam ROI — curated by instructor)
2. Lecture transcripts (in order)
3. Lecture slides (supplemental)
4. Practice exam (reveals exam emphasis)

---

## Evolution

As the wiki grows and the schema needs updating, both the LLM and the user update `CLAUDE.md` together. Corrections during study sessions get filed back into the schema so the same mistake never happens twice.
