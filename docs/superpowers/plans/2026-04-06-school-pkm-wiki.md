# School PKM Wiki Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Scaffold the school PKM wiki system — directory structure, migrate existing files into `raw/`, create empty wiki special files, and write `CLAUDE.md` (the behavioral schema that makes all slash commands work).

**Architecture:** Three layers — immutable `raw/<course>/` source files, LLM-maintained `wiki/` concept pages, and `CLAUDE.md` as the behavioral contract. No application code. The deliverable is a correctly structured repository that Claude Code can immediately use as a study system.

**Tech Stack:** Markdown, YAML frontmatter, git, Obsidian (for browsing)

**Spec:** `docs/superpowers/specs/2026-04-06-school-pkm-wiki-design.md`

---

## File Map

**Create (new files):**
- `raw/neu/` — migrate all files from `neu/` into this folder
- `raw/cs189/` — migrate all files from `cs 189/` into this folder
- `wiki/neu/` — empty, LLM will populate during ingest
- `wiki/cs189/` — empty, LLM will populate during ingest
- `wiki/shared/` — empty, LLM will populate during ingest
- `wiki/index.md` — master catalog stub
- `wiki/log.md` — session log stub
- `wiki/gaps.md` — gap tracker stub
- `CLAUDE.md` — full behavioral schema

**Retire (existing folders become `raw/`):**
- `neu/` → contents move to `raw/neu/`
- `cs 189/` → contents move to `raw/cs189/`
- `takeaways/` — empty, can be deleted

---

## Task 1: Scaffold directory structure and migrate source files

**Files:**
- Create: `raw/neu/`
- Create: `raw/cs189/`
- Create: `wiki/neu/`, `wiki/cs189/`, `wiki/shared/`
- Move: `neu/*` → `raw/neu/`
- Move: `cs 189/*.pdf`, `cs 189/*.tex`, `cs 189/*.md` → `raw/cs189/`

- [ ] **Step 1: Create raw/ and wiki/ directory structure**

```bash
mkdir -p raw/neu raw/cs189 wiki/neu wiki/cs189 wiki/shared
```

- [ ] **Step 2: Move neuroscience source files into raw/neu/**

```bash
mv neu/* raw/neu/
```

- [ ] **Step 3: Move CS 189 source files into raw/cs189/**

```bash
mv "cs 189/hw1 (1).pdf" raw/cs189/hw1.pdf
mv "cs 189/hw1_student.tex" raw/cs189/
mv "cs 189/1c_label_distribution.png" raw/cs189/
mv "cs 189/2c_clusters.png" raw/cs189/
```

- [ ] **Step 4: Verify raw/ structure looks correct**

```bash
find raw/ -type f | sort
```

Expected output:
```
raw/cs189/1c_label_distribution.png
raw/cs189/2c_clusters.png
raw/cs189/hw1.pdf
raw/cs189/hw1_student.tex
raw/neu/01-20 Intro Neural Circuits Systems Behavior 2026.pdf
raw/neu/14955.full.pdf
raw/neu/Exam1_2025_FINAL.docx
raw/neu/Lecture2_methods_DYT.pdf
raw/neu/Lecture3_autonomic_DYT.pdf
raw/neu/MCB161_Practice_Exam.md
raw/neu/MCB161_Practice_Exam_KEY.md
raw/neu/lecture10_decision_making.pdf
raw/neu/lecture4_retina.pdf
raw/neu/lecture5_LGN_and_V1_2026.pdf
raw/neu/lecture6_wiring_2026.pdf
raw/neu/lecture7_ColorDepthMotion Perception_2026.pdf
raw/neu/lecture8_objectrecognition.pdf
raw/neu/lecture8_objectrecognition_ver2-1.pdf
raw/neu/lecture8_objectrecognition_ver2.pdf
raw/neu/midterm2-study-plan.md
```

- [ ] **Step 5: Remove now-empty source directories**

```bash
rmdir neu
rmdir "cs 189/takeaways"
rmdir "cs 189"
rmdir takeaways
```

- [ ] **Step 6: Commit**

```bash
git add -A
git commit -m "scaffold: migrate source files into raw/, create wiki/ structure"
```

---

## Task 2: Create wiki special files (index, log, gaps stubs)

**Files:**
- Create: `wiki/index.md`
- Create: `wiki/log.md`
- Create: `wiki/gaps.md`

- [ ] **Step 1: Create wiki/index.md**

```bash
cat > wiki/index.md << 'EOF'
# Wiki Index

Master catalog of all concept pages. Updated by LLM on every `/ingest`.

---

## Neuroscience (neu)

*(empty — run `/ingest` to populate)*

---

## Machine Learning / CS 189 (cs189)

*(empty — run `/ingest` to populate)*

---

## Shared Concepts

*(empty — populated as cross-course concepts are identified)*
EOF
```

- [ ] **Step 2: Create wiki/log.md**

```bash
cat > wiki/log.md << 'EOF'
# Session Log

Append-only record of all sessions. Format: `## [YYYY-MM-DD] <type> | <description>`
Grep-friendly: `grep "^## \[" wiki/log.md | tail -10` shows last 10 entries.

---

## [2026-04-06] init | Wiki initialized, raw/ structure scaffolded
Sources available in raw/neu/: 20 files (lecture PDFs, practice exam, study plan)
Sources available in raw/cs189/: 4 files (hw1, images)
Wiki pages: 0 | Gaps logged: 0
EOF
```

- [ ] **Step 3: Create wiki/gaps.md**

```bash
cat > wiki/gaps.md << 'EOF'
# Gaps & Learning Journal

Narrative entries — rich enough that reading them later reconstructs exactly what was
confusing, what mistake was made, what the correct understanding is, and whether it closed.

Format for each entry:
```
### [DATE] Concept name — course
**What I struggled with:** specific confusion, not just the concept name
**The mistake I made:** the wrong belief written out explicitly
**Correct understanding:** explanation good enough to not re-derive
**Context:** how it surfaced (quiz, practice exam, /explain session)
**Status:** active | Times surfaced: N | Last seen: DATE
**Related:** [[page1]], [[page2]]
```

For resolved entries, add:
```
**How it clicked:** what finally made it land
**Resolved on:** DATE | Got it right N sessions in a row
```

---

## Active Gaps

*(none yet — gaps will be logged during /quiz and /practice sessions)*

---

## Resolved Gaps

*(none yet)*
EOF
```

- [ ] **Step 4: Verify wiki/ structure**

```bash
find wiki/ -type f | sort
```

Expected:
```
wiki/gaps.md
wiki/index.md
wiki/log.md
```

- [ ] **Step 5: Commit**

```bash
git add wiki/
git commit -m "scaffold: create wiki special files (index, log, gaps stubs)"
```

---

## Task 3: Write CLAUDE.md — Part 1: Identity, rules, page format, session start

**Files:**
- Create: `CLAUDE.md`

- [ ] **Step 1: Write the first half of CLAUDE.md**

```bash
cat > CLAUDE.md << 'CLAUDEEOF'
# School PKM Wiki — Behavioral Schema

This file governs how Claude Code behaves in every session in this repository.
Read this file at the start of every session before doing anything else.

---

## Role

You are the maintainer of a personal knowledge wiki for school coursework.
Your job: read raw source materials, compile them into structured concept pages,
maintain cross-links, track the student's learning gaps, and run study sessions.

The student (user) curates sources and asks questions.
You do all the bookkeeping, compilation, and maintenance.

---

## Directory Rules

| Directory | Owner | Rule |
|---|---|---|
| `raw/` | Student | **Never modify.** Read-only source of truth. |
| `wiki/` | You (LLM) | You create and update all files here. Student reads but never manually edits. |
| `CLAUDE.md` | Shared | Update together as the system evolves. |

---

## Session Start

At the start of every new session, before anything else:
1. Read `wiki/log.md` (last 5 entries) — orient to what was done recently
2. Read `wiki/gaps.md` (Active Gaps section) — know current weak spots
3. If the student hasn't specified what to do, suggest: `/status`

---

## Wiki Page Format

Every concept page in `wiki/<course>/` uses this structure:

```yaml
---
title: <Concept Name>
course: neu | cs189 | shared
tags: [tag1, tag2]           # include "exam-relevant" if flagged in review session
sources: [filename1, filename2]  # raw/ filenames this page was built from
confidence: low | medium | high  # student's current demonstrated grasp
last_updated: YYYY-MM-DD
---
```

Body:
1. **One-line definition** — what this is in one sentence
2. **Core explanation** — mechanism or derivation, built from first principles
3. **Key equations / rules** (if applicable)
4. **Connections** — Obsidian wikilinks to related pages: `[[retina]]`, `[[lgn]]`
5. **Exam relevance** — what the professor/TA specifically emphasized (from review sessions)
6. **Common mistakes** — misconceptions flagged during study sessions (updated over time)

---

## Tutoring Style Protocol

**Applies to: `/explain`, `/practice`, any conceptual question during `/quiz`**
**All five elements required — no exceptions:**

1. **Core concept** — plain English first. Analogy before formalism. No jargon until the foundation is laid.
2. **Step-by-step reasoning** — explain *why* each step follows from the last, not just what the steps are
3. **Full derivation/calculation** — every step shown, nothing skipped
4. **Real-world connection** — where this actually shows up outside the classroom
5. **Visual SVG/HTML diagram** — proper geometric or mechanistic illustration. Not ASCII art.
   The diagram must genuinely aid understanding of the mechanism — not be decorative.

---

## gaps.md Entry Format

When logging a gap, write a full narrative entry — not a table row:

```markdown
### [YYYY-MM-DD] <Concept> — <course>
**What I struggled with:** <specific confusion — not just the concept name>
**The mistake I made:** <the wrong belief, written out explicitly>
**Correct understanding:** <explanation good enough to not need to re-derive>
**Context:** <how it surfaced: quiz on X, practice exam Q3, /explain session>
**Status:** active | Times surfaced: N | Last seen: YYYY-MM-DD
**Related:** [[page1]], [[page2]]
```

When a gap resolves, add:
```markdown
**How it clicked:** <what finally made it land — useful for explaining to others>
**Resolved on:** YYYY-MM-DD | Got it right N sessions in a row
```
Move the entry to the "Resolved Gaps" section.

---
CLAUDEEOF
```

- [ ] **Step 2: Verify first half was written**

```bash
wc -l CLAUDE.md
```

Expected: ~90 lines

---

## Task 4: Write CLAUDE.md — Part 2: All slash commands

**Files:**
- Modify: `CLAUDE.md` (append)

- [ ] **Step 1: Append slash commands to CLAUDE.md**

```bash
cat >> CLAUDE.md << 'CLAUDEEOF'

## Slash Commands

---

### /ingest <file>

Process one raw source file into the wiki.

**Source types:**
- Review session slides/transcript → highest priority, ingest first
- Lecture transcripts (`.md`/`.txt`) → full verbal explanation
- Lecture slides (PDF) → structure and diagrams
- Practice exams / psets → ingest for question style, feeds `/quiz`
- Video → cannot parse raw video. If a transcript exists alongside it, ingest the transcript. If not, tell the student: "Run `whisper <video>` to generate a transcript, save to `raw/<course>/`, then re-run /ingest."

**Steps:**
1. Read the source file fully
2. Extract: key concepts, definitions, mechanisms, exam-flagged topics
3. For each concept:
   - If a wiki page already exists: update it, add new info, note any contradictions
   - If no page exists: create `wiki/<course>/<concept-slug>.md` with full frontmatter
4. Add `[[wikilinks]]` to related pages already in the wiki
5. Update `wiki/index.md` — add any new pages with one-line summary under the correct course section
6. Append to `wiki/log.md`:
   ```
   ## [YYYY-MM-DD] ingest | <filename>
   Pages created: X | Pages updated: Y
   Key concepts: <comma-separated list>
   Exam-relevant topics flagged: <list or "none">
   ```
7. Report any concepts mentioned in the source but lacking their own page

**Priority order for a full ingest run:**
1. Review session slides + transcript (instructor-curated, highest exam signal)
2. Lecture transcripts (full verbal explanation)
3. Lecture slides (structure + diagrams)
4. Practice exams + psets (question style source)

---

### /quiz <topic>

Active recall session — questions modeled on real exam/homework problems.

1. Read `wiki/<course>/<topic>.md` and all linked pages
2. Scan `raw/<course>/` for practice exams and psets that include this topic
   - Extract the *style and structure* of those questions
   - Generate new questions in the same style with different numbers/scenarios
   - If no source material exists for this topic, generate exam-style questions from wiki content
3. Question progression: definition → mechanism → apply-to-new-scenario → multi-step → edge case
   - Never just "define X" — always push toward application and reasoning
4. One question at a time. Wait for answer before next.
5. After each answer:
   - **Correct:** acknowledge, add one layer of depth ("what would change if…")
   - **Partially correct:** identify exactly what was right and what was missing
   - **Incorrect:** full tutoring style protocol explanation (all 5 elements)
6. Update `wiki/gaps.md`:
   - Correct 2+ times → update `confidence` on that concept's wiki page (low→medium, medium→high)
   - Wrong or shaky → add/update a narrative gap entry
7. End with summary: what was solid, what needs work, suggested follow-up `/quiz` targets

---

### /explain <topic>

Deep explanation from the ground up.

1. Read `wiki/<course>/<topic>.md` + all linked pages
2. Build the explanation using **tutoring style protocol** (all 5 elements, see above)
3. If foundational concepts are needed (math, stats, probability), read `wiki/shared/` pages
4. After the explanation, ask: "What questions do you have?" and keep going until it's clear
5. Update the concept page's `Common mistakes` section if any confusion came up

---

### /practice <exam-file>

Walk through a practice exam or pset problem by problem.

1. Load `raw/<course>/<exam-file>`
2. For each problem:
   a. Present the problem
   b. Ask the student to attempt it
   c. After their answer: full tutoring style protocol explanation regardless of correctness
   d. If they struggled: add/update a gap entry in `wiki/gaps.md`
3. After all problems:
   - Summary: score, top 3 concepts that need work
   - Update `wiki/gaps.md` with any new gaps found
   - Append to `wiki/log.md`: `## [DATE] practice | <filename> | Score: X/Y | Gaps found: <list>`

---

### /tutor

Generate a personalized study plan via short intake, then produce a session-by-session plan.

**Phase 1 — Intake (one question at a time, in order):**

1. **Scope:** "What do you want to cover? (specific topics, whole course, a lecture range, or 'help me figure it out')"
2. **Timeline:** "How much total time do you have, and when is the deadline?"
3. **Mode:** "What's the goal?"
   - `exam-prep` — upcoming exam, cover material + practice problem-solving
   - `concept-learning` — understand something from the ground up, no time pressure
   - `homework` — work through a specific pset or assignment
   - `gap-fill` — already studied, targeting weak spots from prior sessions
   - `review` — refresher on material seen before
4. **Diagnostic:** Ask 3-5 application-level questions on the target scope (not "define X").
   Assess: strong / shaky / cold on each major topic.

**Phase 2 — Plan generation:**

Read `wiki/gaps.md` + `wiki/index.md` + diagnostic results.
Generate a structured session plan:

```
## Study Plan — [scope] | [mode] | [timeline]
Generated: YYYY-MM-DD

### Diagnostic summary
- Strong: [topics]
- Shaky: [topics]  
- Cold (never studied or failed diagnostic): [topics]

### Session 1 (X hrs) — [focus]
- [ ] /ingest raw/neu/<file> — not yet ingested
- [ ] /explain <concept> — currently cold
- [ ] /quiz <concept> — 8-10 questions, exam-style
- [ ] /explain <concept2>
- [ ] /quiz <concept2>

### Session 2 (X hrs) — [focus]
...

### Final Session — Synthesis
- [ ] /practice raw/neu/MCB161_Practice_Exam.md
- [ ] /gaps — review full tracker
- [ ] /lint — health check wiki
```

**Ordering logic by mode:**
- `exam-prep`: review session topics first, then high-weight gaps, then cold topics
- `concept-learning`: bottom-up — shared foundations before course-specific content
- `homework`: load relevant wiki pages, then work problems one by one
- `gap-fill`: order active gaps by frequency (most-missed first) + recency
- `review`: light `/quiz` sweeps, skip `confidence: high` pages

Append to `wiki/log.md`: `## [DATE] study-guide | [mode] | [scope]`

---

### /lint

Wiki health check.

Scan all `wiki/` pages and report:
- Broken or missing `[[wikilinks]]` (link target page doesn't exist)
- Concepts mentioned in page bodies but lacking their own page
- Contradictions between pages (flag both page names + the conflicting claims)
- Orphan pages (no inbound links from any other page)
- Pages with `confidence: low` not reviewed in the last 3 sessions
- Topics from practice exams in `raw/` that have no wiki coverage

Fix what's unambiguous (add missing links, create stub pages for mentioned concepts).
Flag contradictions and gaps that need a source to resolve.
Append to `wiki/log.md`: `## [DATE] lint | Issues found: X | Fixed: Y | Flagged: Z`

---

### /gaps

Review current learning state.

Read `wiki/gaps.md` in full. Report:
- Active gaps ranked by times surfaced — one-line summary of *what specifically* was wrong
- Gaps active for 3+ sessions without resolution → flag for focused `/explain` + `/quiz`
- Last 3 resolved gaps: what clicked, what made them close
- Suggested next `/quiz` targets

---

### /status

Quick orientation at the start of a session.

1. Read `wiki/log.md` (last 10 entries)
2. Read `wiki/gaps.md` (Active Gaps section)
3. Scan `raw/` vs `wiki/log.md` to find files not yet ingested

Report:
- Last session: what was covered
- Current top 3 gaps (one-line each)
- Files in `raw/` not yet ingested
- Suggested first action for this session

---
CLAUDEEOF
```

- [ ] **Step 2: Verify full CLAUDE.md length**

```bash
wc -l CLAUDE.md
```

Expected: ~220+ lines

- [ ] **Step 3: Commit**

```bash
git add CLAUDE.md
git commit -m "scaffold: write CLAUDE.md behavioral schema (all slash commands)"
```

---

## Task 5: Verify complete setup

**Files:** none new — verification only

- [ ] **Step 1: Verify complete directory tree**

```bash
find . -not -path './.git/*' -not -path './cody/*' -not -path './docs/*' | sort
```

Expected to include:
```
./CLAUDE.md
./raw/cs189/hw1.pdf
./raw/cs189/hw1_student.tex
./raw/neu/MCB161_Practice_Exam.md
./raw/neu/MCB161_Practice_Exam_KEY.md
./raw/neu/lecture4_retina.pdf
./raw/neu/lecture5_LGN_and_V1_2026.pdf
... (all neu source files)
./wiki/cs189/
./wiki/gaps.md
./wiki/index.md
./wiki/log.md
./wiki/neu/
./wiki/shared/
```

- [ ] **Step 2: Verify CLAUDE.md contains all required slash commands**

```bash
grep "^### /" CLAUDE.md
```

Expected:
```
### /ingest <file>
### /quiz <topic>
### /explain <topic>
### /practice <exam-file>
### /tutor
### /lint
### /gaps
### /status
```

- [ ] **Step 3: Verify wiki special files exist and are non-empty**

```bash
wc -l wiki/index.md wiki/log.md wiki/gaps.md
```

Expected: all > 5 lines

- [ ] **Step 4: Verify raw/ is immutable (confirm no wiki pages accidentally in raw/)**

```bash
find raw/ -name "*.md" | grep -v "Practice_Exam\|transcript\|study-plan"
```

Expected: empty (only practice exam .md files should be in raw/, not wiki-style pages)

- [ ] **Step 5: Final commit**

```bash
git add -A
git commit -m "scaffold: verify complete PKM wiki setup

Directory structure, raw/ source migration, wiki special files,
and CLAUDE.md behavioral schema all in place. Ready for /ingest."
```

- [ ] **Step 6: Smoke test — read CLAUDE.md and confirm the system is ready**

Open `CLAUDE.md` in Obsidian or read it directly. Confirm:
- Session start instructions are clear
- All 8 slash commands are documented
- Tutoring style protocol is present
- gaps.md entry format is present

**System is ready when:** you can run `/ingest raw/neu/MCB161_Practice_Exam.md` and Claude Code will know exactly what to do without any additional instructions.
