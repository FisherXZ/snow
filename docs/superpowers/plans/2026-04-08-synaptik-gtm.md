# Synaptik GTM Plan — April 8, 2026

## Core Message

"Karpathy described LLM wikis. I built it for my Berkeley classes. Here's the template."

**Value prop:** Drop lecture PDFs in a folder, type `/ingest`. AI builds a structured wiki, quizzes you, tracks your gaps, compounds over sessions. One-click GitHub template — no install, no dependencies.

---

## Content Needed Before Posting

1. **30-sec screen recording** — drop PDF into `raw/`, run `/ingest`, wiki pages appear (hero asset)
2. **Screenshot: Obsidian graph view** — wiki with connected nodes
3. **Screenshot: `/quiz` session** — question + feedback loop in action

Record with QuickTime → trim → export. Do this as soon as repos are live.

---

## Post Order

### Wave 1 — Same hour, Day 1

| Platform | Language | Angle |
|----------|----------|-------|
| X/Twitter | English | "Karpathy described LLM wikis. I built it." Thread + screen recording |
| r/ClaudeCode | English | Technical: CLAUDE.md schema + slash commands + screenshots |

### Wave 2 — 3-4 hours later

| Platform | Language | Angle |
|----------|----------|-------|
| r/ObsidianMD | English | "AI-maintained Obsidian vault for studying" + graph view screenshot |
| r/berkeley | English | "Open-sourced my study tool, pre-loaded with 61A/61B/Data8" |
| Hacker News | English | "Show HN: Synaptik — implements Karpathy's LLM wiki as a study template" |

### Wave 3 — Day 2

| Platform | Language | Angle |
|----------|----------|-------|
| 小红书 | Chinese | 用AI自动整理笔记+出题考你，screen recording + 图文 |
| LinkedIn | English | Personal narrative + quick tech overview + how to use |
| Berkeley Discord | English | Casual: "open-sourced my study tool this semester" + link |

---

## Draft Copy

### X/Twitter Thread

**1/** 5 days ago @karpathy described "LLM Knowledge Bases" — using AI to compile raw sources into a persistent wiki instead of querying every time.

I've been building exactly this for my Berkeley courses. Today I'm open-sourcing it.

github.com/fischerxz/synaptik

**2/** How it works:
- Drop lecture PDFs into a folder
- Type `/ingest`
- AI builds structured wiki pages with cross-links, provenance tags, and confidence levels

[attach screen recording]

**3/** But the wiki is just the start.
- `/quiz` — exam-style questions that track what you get wrong
- `/gaps` — shows exactly what to study next, ranked by frequency
- `/explain` — ground-up explanations with diagrams

Every session compounds. Your weak spots close over time.

**4/** It's a GitHub template — one click, zero dependencies. Works with any course, any subject.

Pre-loaded Berkeley version with CS 61A, 61B, and Data 8: github.com/fischerxz/synaptik-berkeley

Built with @ClaudeCode slash commands + plain markdown. MIT licensed.

---

### 小红书 (Chinese)

**标题：** 用AI自动帮你整理课堂笔记 开源了

在Berkeley上课笔记太多根本整理不过来，所以写了一个工具：

把lecture PDF丢进文件夹 → 输入 /ingest → AI自动生成结构化Wiki，概念之间自动关联

还能：
- /quiz 出题考你，自动记录你哪里薄弱
- /gaps 告诉你下次该复习什么
- /explain 从零讲解任何概念，带图

每次学习都在积累，越用越懂你的弱点

GitHub一键模板，免费开源，什么课都能用
已经预装了Berkeley的CS 61A、61B、Data 8

[screen recording]

#留学生学习 #AI学习工具 #Berkeley #开源 #学习方法

---

### LinkedIn

As a Berkeley student, I was spending more time organizing notes than actually studying.

Lectures pile up. PDFs sit unread. By midterm season you're drowning in material you half-remember.

So I built synaptik — an AI-maintained knowledge wiki that grows with you.

**How it works:**
1. Drop your lecture PDFs, transcripts, or notes into a folder
2. Type `/ingest` — AI compiles them into structured wiki pages with cross-links
3. Type `/quiz` — get exam-style questions that track your weak spots
4. Type `/gaps` — see exactly what to review next

Every session compounds. The wiki gets smarter. Your gaps close.

**Tech:** GitHub template repo, zero dependencies. Markdown + one Python file + Claude Code slash commands. Works in Obsidian, VS Code, or any markdown viewer.

I pre-loaded a Berkeley version with CS 61A, CS 61B, and Data 8 for anyone at Cal who wants to try it.

Open source (MIT): [link]

Inspired by Andrej Karpathy's recent post on LLM Knowledge Bases — this is the student-facing implementation of that architecture.

---

### r/ClaudeCode

**Title:** Show r/ClaudeCode: synaptik — AI-maintained study wiki built with slash commands

I built a GitHub template that turns Claude Code into a study system. You drop lecture PDFs into `raw/<course>/`, run `/ingest`, and it compiles structured wiki pages with cross-links, provenance tags, and confidence tracking.

9 slash commands:
- `/ingest` — process source material into wiki pages
- `/quiz` — exam-style active recall with gap tracking (3 modes: quick check, exam prep, gap attack)
- `/explain` — ground-up explanation with diagrams
- `/practice` — walk through practice exams problem by problem
- `/tutor` — generate a personalized study plan
- `/gaps` — review your knowledge gap tracker
- `/save` — file good explanations back into the wiki
- `/lint` — wiki health check
- `/status` — session orientation

The whole thing is a CLAUDE.md behavioral schema + one Python file (wiki_guard.py for slug dedup and cache). Zero dependencies beyond Claude Code and Python stdlib.

Every `/quiz` session automatically updates a gap tracker (wiki/gaps.md) — wrong answers get logged with what specifically was wrong, and concepts you nail repeatedly get their confidence upgraded. Over time the system knows exactly what you're weak on.

Works in Obsidian (wikilinks + graph view), VS Code, or any markdown viewer.

**Template:** github.com/fischerxz/synaptik
**Berkeley version** (pre-loaded with CS 61A, 61B, Data 8): github.com/fischerxz/synaptik-berkeley

Inspired by Karpathy's recent LLM Knowledge Base post — this is a ready-to-use implementation of that architecture for students.

MIT licensed. Feedback welcome.

---

### r/ObsidianMD

**Title:** Using Obsidian + Claude Code as an AI-maintained study wiki

I built a system where Claude Code maintains an Obsidian vault for me. I drop lecture PDFs into a folder, run `/ingest`, and it creates structured wiki pages with `[[wikilinks]]`, provenance tags, and confidence levels.

The vault has:
- Concept pages with cross-links (graph view looks great)
- A gap tracker that logs exactly what I get wrong during quizzes
- Session log so the AI knows what was covered last time
- Provenance comments on every fact (which source PDF it came from)

It's a GitHub template — one click to get started. The AI behavior is defined in a CLAUDE.md file, so everything is transparent and customizable.

I've been using it for my Berkeley neuroscience and CS courses this semester. Open-sourcing it today.

[Obsidian graph view screenshot]

github.com/fischerxz/synaptik

---

### r/berkeley

**Title:** Open-sourced my AI study tool — pre-loaded with 61A, 61B, and Data 8

Built an AI study wiki this semester and open-sourced it. You drop lecture materials into a folder, and it compiles structured notes with cross-links and quizzes you on them.

Pre-loaded a Berkeley version with CS 61A, CS 61B, and Data 8 materials so you can try it immediately.

Commands: `/ingest` (build wiki from lectures), `/quiz` (exam-style questions), `/explain` (ground-up explanations), `/gaps` (what to study next).

Requires Claude Code (free tier works). GitHub template — one click to start.

github.com/fischerxz/synaptik-berkeley

Happy to answer questions. Built this because I was drowning in lecture PDFs and needed something that actually tracked what I didn't know.

---

### Hacker News

**Title:** Show HN: Synaptik – AI-maintained study wiki (LLM wiki concept as a GitHub template)

**First comment:**

Synaptik is a GitHub template that turns Claude Code into a study system. Drop lecture PDFs/transcripts into raw/, type /ingest, and the AI compiles structured wiki pages with cross-links, provenance tags, and confidence tracking.

The key idea (inspired by Karpathy's recent LLM Knowledge Base post): do the heavy processing at ingestion time, not query time. The wiki is the artifact. Every session compounds — quizzes update a gap tracker, explanations get filed back into pages, confidence levels adjust based on performance.

Architecture: one CLAUDE.md behavioral schema + 9 self-contained slash commands + one Python file (stdlib only) for slug dedup and SHA256 caching. No dependencies, no build step, no package manager.

I built this for my own Berkeley courses (neuroscience, CS). Open-sourcing it because the pattern works for any subject.

---

## First 100 Stars Strategy

- DM classmates / study group to star before public posts go live
- Post in Berkeley CS class Ed/Piazza threads if appropriate
- Cross-link between platforms (X thread links to Reddit, Reddit links to HN)
- Each platform post should go up within the same day to compound visibility

## Key References

- Karpathy's LLM wiki post (April 3, 2026): x.com/karpathy/status/2039805659525644595
- Karpathy's gist: gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
- gstack launch pattern: personal narrative + zero-friction install → 10K stars in 48hrs
- Superpowers pattern: blog post explaining philosophy → 93K stars over 5 months
