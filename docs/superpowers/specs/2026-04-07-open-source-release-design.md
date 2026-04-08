# Open Source Release Design — School PKM Wiki

**Date:** 2026-04-07
**Status:** Draft
**Approach:** B (Starter Kit) — template + demo content + new features

---

## 1. Positioning

### What this is
An AI-maintained study wiki. Drop lecture PDFs, transcripts, and practice exams into `raw/`. The LLM compiles them into structured wiki pages, quizzes you, tracks your gaps, and compounds your knowledge session over session.

### One-line pitch
> "Your AI maintains the wiki. You just study."

### How this differs from graphify / NotebookLM / Khanmigo
| | School Wiki | graphify | NotebookLM | Khanmigo |
|---|---|---|---|---|
| Output | Readable wiki pages | Knowledge graph | Chat answers | Chat answers |
| Study loop | /quiz → gap → /explain → resolve | None | None | Tutoring only |
| Persistence | Wiki compounds across sessions | Graph persists | Per-notebook | Per-session |
| Gap tracking | Narrative journal with resolution arc | None | None | None |
| Non-technical friendly | Clone + `/ingest` | pip + CLI + tree-sitter | Google account | Khan account |
| Ownership | Local markdown files, you own everything | Local JSON | Google cloud | Khan cloud |

**Moat:** The compounding study loop. No other tool closes the cycle: ingest → study → identify gap → close gap → wiki gets smarter.

---

## 2. Template Repository Structure

```
school-wiki/                          # GitHub template repo
├── CLAUDE.md                         # Behavioral schema (generalized, no hardcoded courses)
├── README.md                         # Hero GIF + quickstart + platform table
├── README.zh-CN.md                   # Chinese version for Xiaohongshu/WeChat
├── raw/                              # Student drops sources here
│   └── .gitkeep
├── wiki/
│   ├── index.md                      # Master catalog (auto-populated by /ingest)
│   ├── log.md                        # Session log (append-only)
│   ├── gaps.md                       # Learning journal
│   └── visuals/                      # HTML diagrams from /explain sessions
│       └── .gitkeep
├── examples/                         # Before→after demo (read-only reference)
│   ├── raw/                          # 2-3 sample source files
│   │   ├── sample-lecture-slides.pdf
│   │   └── sample-practice-exam.md
│   └── wiki/                         # What /ingest produces from those sources
│       ├── index.md
│       ├── log.md
│       ├── gaps.md
│       └── bio/
│           ├── cell_membrane.md
│           ├── action_potential.md
│           └── synaptic_transmission.md
├── .github/
│   ├── social-preview.png            # 1280x640 for link unfurling
│   └── ISSUE_TEMPLATE/
│       ├── bug_report.md
│       └── feature_request.md
└── LICENSE                           # MIT
```

### Key decisions:
- **No `package.json`, no `requirements.txt`, no build step.** Zero dependencies. This is a prompt + folder structure.
- **`examples/` is read-only reference** — students look at it to understand what they'll get, then delete it and start with their own `raw/`.
- **GitHub Template button enabled** — "Use this template" creates a clean repo with no commit history.

---

## 3. New Features for Open Source Release

### 3.1 Course Auto-Detection

**Current problem:** CLAUDE.md has `neu/` and `cs189/` hardcoded.

**Fix:** Replace all hardcoded course references with auto-detection:
```
Scan raw/ for subdirectories → each subdirectory = a course
e.g., raw/biology/ → wiki/biology/
      raw/cs101/   → wiki/cs101/
```

CLAUDE.md change: replace every mention of `neu` or `cs189` with:
> "Detect courses from `raw/` subdirectories. Each subdirectory under `raw/` is a course. Create corresponding `wiki/<course>/` directories."

### 3.2 Content Provenance Labels (from graphify)

Tag wiki content with source type:

```markdown
<!-- source: EXTRACTED from "02_23 Touch 1.pdf", slide 14 -->
Merkel cells respond to sustained pressure with slowly adapting responses.

<!-- source: INFERRED — synthesized across Touch 1 + Touch 2 lectures -->
The distinction between SA1 and RA1 afferents maps to the difference between texture perception (SA1) and flutter/vibration detection (RA1).
```

Implementation: Add to CLAUDE.md's Wiki Page Format section:
- Every factual claim gets an HTML comment with `EXTRACTED` (directly from source) or `INFERRED` (LLM synthesis)
- HTML comments are invisible in Obsidian/Notion rendering but searchable

### 3.3 SHA256 Ingest Caching

**Problem:** Re-running `/ingest` on unchanged files wastes time and tokens.

**Fix:** Maintain `wiki/.ingest-cache.json`:
```json
{
  "raw/bio/lecture1.pdf": {
    "sha256": "a1b2c3...",
    "last_ingested": "2026-04-07",
    "pages_created": ["cell_membrane", "action_potential"]
  }
}
```

On `/ingest`:
1. Compute SHA256 of each raw file
2. Skip files whose hash matches cache
3. Only process new or modified files
4. Report: "Skipped 15 unchanged files, processing 3 new/modified"

### 3.4 wiki/visuals/ — Shareable HTML Diagrams

Every `/explain` session that produces an SVG/HTML diagram also saves it to:
```
wiki/visuals/<concept-slug>.html
```

Each file is a standalone HTML page (no external dependencies) that:
- Renders the diagram with Notion-style light theme
- Includes a title and one-line description
- Can be opened in any browser, shared via link, embedded in Notion

CLAUDE.md addition to `/explain`:
> "After generating a visual diagram, save it as a standalone HTML file in `wiki/visuals/<concept-slug>.html`. The file must be self-contained (inline CSS/SVG, no external dependencies)."

### 3.5 Cross-Ingest — Import a Friend's Wiki

**Problem:** Two students with the same raw PDFs will get differently structured wikis. Merging file trees doesn't work.

**Solution:** Cross-ingest treats another wiki as a *source*, not a merge target:

```
/cross-ingest <path-to-friend's-wiki/>
```

Steps:
1. Read all `.md` files in the provided path
2. For each page, extract concepts and facts
3. For each concept:
   - If your wiki already has it: compare, add anything new, flag contradictions
   - If your wiki doesn't have it: create a new page in your structure
4. Tag all cross-ingested content: `<!-- source: CROSS-INGEST from <friend>/<filename> -->`
5. Log to `wiki/log.md`: `## [DATE] cross-ingest | <path> | Pages created: X | Pages updated: Y`

This preserves your canonical structure while pulling in knowledge you're missing.

### 3.6 Deterministic Slug Convention

**Problem:** Same concept → different slugs across runs (`retina_circuitry` vs `retinal_circuit` vs `retina_processing`).

**Fix:** Add slug rules to CLAUDE.md:
1. Use the **shortest unambiguous noun** as the slug: `retina`, not `retina_processing_overview`
2. Prefer singular: `retina` not `retinas`
3. Multi-word concepts use underscores: `action_potential`, `receptive_field`
4. Never include verbs or adjectives unless they're part of the canonical name: `hebbian_learning` (yes), `important_retina_facts` (no)
5. Before creating a new page, check if a page with a similar slug already exists. If so, update the existing page.
6. `/lint` checks for near-duplicate slugs and suggests merges

---

## 4. Presentation Layer

### Technical students (default)
- **Obsidian**: Symlink `wiki/` into an Obsidian vault. Wikilinks, graph view, search all work natively.
- **VSCode/Cursor**: Markdown preview, extensions for wikilinks. Already installed for CS students.
- **Setup instructions in README:** 3 lines for Obsidian symlink, 2 lines for VSCode.

### Non-technical students (future, v2)
- **Notion**: Export wiki pages to Notion via API or manual import. Loses auto-sync — student re-exports after each session.
- **This is a v2 problem.** Ship with Obsidian/VSCode first, add Notion export when there's demand.

---

## 5. Content & Launch Strategy

### README Structure
1. **Hero GIF** (above fold) — 15-second loop: raw PDF → `/ingest` → wiki page appears in Obsidian
2. **One-line pitch:** "Your AI maintains the wiki. You just study."
3. **Quickstart** (3 steps, under 60 seconds):
   ```
   1. Use this template → clone your repo
   2. Drop lecture PDFs into raw/<course>/
   3. Open in Claude Code → type /ingest
   ```
4. **What you get** — screenshot of wiki page + gaps.md + quiz session
5. **Commands table** — 9 slash commands, one line each
6. **Setup for Obsidian** — 3-line symlink instructions
7. **FAQ** — "Do I need to code?" (No.) "What courses work?" (Any.) "Is my data private?" (Yes, local only.)

### Chinese README (README.zh-CN.md)
Same structure, translated. Key framing differences for Xiaohongshu:
- "AI学习助手" not "LLM Wiki"
- "学习笔记自动整理" not "knowledge management"
- Lifestyle/study tool positioning, show Obsidian UI output screenshots

### Social Content Per Platform

| Platform | Format | Content | CTA |
|---|---|---|---|
| **X (Twitter)** | 60s screen recording + thread | Show the full loop: PDF → ingest → wiki → quiz → gap logged → gap resolved | Link to GitHub |
| **TikTok / Reels** | 30s vertical, captions | "I built an AI that studies FOR me" → show before/after | "Link in bio" |
| **LinkedIn** | Text post + 4 screenshots | "How I'm using AI to actually learn, not just summarize" — before/after organization + gap journal | Link to GitHub |
| **Xiaohongshu** | 9-image carousel + text | 1: hook (学习神器), 2-7: screenshots of wiki/quiz/gaps, 8: setup steps, 9: link | Comment for link |
| **WeChat** | Article (公众号) | Full walkthrough with screenshots — "如何用AI帮你真正学会，而不只是整理笔记" | QR code to GitHub |

### Demo Content for examples/ Folder
Use **generic biology** (not our actual NEU notes):
- `sample-lecture-slides.pdf` — 10 slides on cell biology basics (can generate or find CC-licensed)
- `sample-practice-exam.md` — 5 short-answer questions on the same topic
- `examples/wiki/` — the output from ingesting those files

This shows the before→after without leaking copyrighted course material.

### GitHub Repo Settings
- **Template repository**: enabled
- **Topics**: `study`, `wiki`, `ai`, `claude`, `obsidian`, `knowledge-management`, `study-tool`, `personal-wiki`, `exam-prep`, `learning`
- **Social preview**: 1280x640 image showing wiki page + gap tracker side by side
- **Discussions**: enabled (for sharing course templates, custom commands)

---

## 6. Implementation Roadmap

### Phase 1 — Generalize (before open source)
- [ ] Remove all hardcoded `neu/`, `cs189/` from CLAUDE.md → auto-detect from `raw/`
- [ ] Add slug convention rules to CLAUDE.md
- [ ] Add provenance labels (`EXTRACTED`/`INFERRED`) to Wiki Page Format section
- [ ] Add `wiki/visuals/` convention to `/explain` command
- [ ] Add `/cross-ingest` command to CLAUDE.md
- [ ] Add SHA256 caching to `/ingest` command

### Phase 2 — Build template repo
- [ ] Create clean repo (no commit history from personal use)
- [ ] Write README.md with hero GIF placeholder
- [ ] Write README.zh-CN.md
- [ ] Create `examples/` with generic bio content
- [ ] Add `.github/` (social preview, issue templates)
- [ ] Add LICENSE (MIT)

### Phase 3 — Content production
- [ ] Record 60s screen recording (hero GIF + social content)
- [ ] Take 4 screenshots for LinkedIn post (wiki page, gaps.md, quiz session, Obsidian view)
- [ ] Create 9-image Xiaohongshu carousel
- [ ] Write WeChat article draft

### Phase 4 — Launch
- [ ] Post X thread (Tuesday or Wednesday morning PST)
- [ ] Post LinkedIn (same day, 2 hours later)
- [ ] Post TikTok/Reels (same day, evening)
- [ ] Post Xiaohongshu (next day, 9am Beijing time)
- [ ] Publish WeChat article (same day as Xiaohongshu)
- [ ] Submit to r/ObsidianMD, r/selfhosted, r/StudyTips

---

## 7. Success Metrics (first 30 days)

| Metric | Target |
|---|---|
| GitHub stars | 100+ |
| Template uses ("Use this template" clicks) | 20+ |
| Issues/Discussions opened | 10+ (signal of real usage) |
| X impressions on launch thread | 50K+ |
| Xiaohongshu saves | 500+ |

---

## 8. Open Questions

1. **License:** MIT is standard, but should we consider a more permissive/viral license?
2. **Example content licensing:** Need CC-licensed or self-created biology content for `examples/`
3. **Notion export:** When to build this? Wait for demand signal or ship with v1?
4. **Multi-platform support:** Follow graphify's pattern for Codex/OpenCode later?
5. **Community course templates:** Allow PRs that add `templates/chemistry/`, `templates/history/`?
