# Wiki Guardrails Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add programmatic guardrails (SHA256 caching, slug registry, frontmatter validation) so the wiki doesn't depend solely on LLM prompt adherence.

**Architecture:** Two layers, like Apple's camera — simple experience on top, computational enhancement underneath.

- **Layer 1 (the protocol):** CLAUDE.md is self-sufficient. All rules (slug conventions, provenance labels, course auto-detection, lint checks) work on ANY LLM, ANY platform, with zero code. This is the product.
- **Layer 2 (the guardrails):** `wiki_guard.py` (Python stdlib) silently enforces Layer 1 rules when running on Claude Code. Auto-fires via hooks — the user never calls it, never sees it. If you delete `wiki_guard.py`, everything still works. It's the ISP, not the camera.

**Design constraint:** wiki_guard.py must NEVER appear in user-facing docs, README quickstart, or slash command descriptions. It is invisible infrastructure.

**Tech Stack:** Python 3.10+ stdlib only (hashlib, json, pathlib, difflib, re, sys). No pip install.

---

## File Structure

| File | Action | Responsibility |
|---|---|---|
| `wiki_guard.py` | Create | SHA256 caching, slug registry, frontmatter validation, quick lint |
| `wiki/.slugs.json` | Create (generated) | Slug → title mapping, read by LLM before creating pages |
| `wiki/.ingest-cache.json` | Create (generated) | File path → SHA256 hash, tracks what's been ingested |
| `CLAUDE.md` | Modify | Add course auto-detection, provenance labels, slug rules, visuals, guardrail references |
| `.claude/settings.local.json` | Modify | Add PostToolUse hook for auto-validation |
| `tests/test_wiki_guard.py` | Create | Unit tests for all wiki_guard.py functions |

---

## Task 1: Test infrastructure + cache module

**Files:**
- Create: `tests/test_wiki_guard.py`
- Create: `wiki_guard.py` (cache functions only)

- [ ] **Step 1: Create test file with cache tests**

```python
# tests/test_wiki_guard.py
import json
import os
import tempfile
from pathlib import Path

# We'll import from wiki_guard after setting up paths
import sys

def setup_test_env(tmp_path):
    """Create a minimal project structure for testing."""
    raw_dir = tmp_path / "raw" / "bio"
    raw_dir.mkdir(parents=True)
    wiki_dir = tmp_path / "wiki"
    wiki_dir.mkdir(parents=True)

    # Create a fake raw file
    lecture = raw_dir / "lecture1.pdf"
    lecture.write_bytes(b"fake pdf content for testing")

    return raw_dir, wiki_dir, lecture


def test_file_hash_deterministic(tmp_path):
    """Same content always produces same hash."""
    raw_dir, wiki_dir, lecture = setup_test_env(tmp_path)
    sys.path.insert(0, str(tmp_path))

    # Copy wiki_guard.py to tmp_path so we can override ROOT
    import wiki_guard
    wiki_guard.ROOT = tmp_path
    wiki_guard.RAW_DIR = tmp_path / "raw"
    wiki_guard.WIKI_DIR = tmp_path / "wiki"
    wiki_guard.CACHE_FILE = tmp_path / "wiki" / ".ingest-cache.json"

    h1 = wiki_guard.file_hash(lecture)
    h2 = wiki_guard.file_hash(lecture)
    assert h1 == h2
    assert len(h1) == 64  # SHA256 hex length


def test_file_hash_changes_with_content(tmp_path):
    """Different content produces different hash."""
    raw_dir, wiki_dir, lecture = setup_test_env(tmp_path)
    sys.path.insert(0, str(tmp_path))
    import importlib
    import wiki_guard
    importlib.reload(wiki_guard)
    wiki_guard.ROOT = tmp_path
    wiki_guard.RAW_DIR = tmp_path / "raw"
    wiki_guard.WIKI_DIR = tmp_path / "wiki"
    wiki_guard.CACHE_FILE = tmp_path / "wiki" / ".ingest-cache.json"

    h1 = wiki_guard.file_hash(lecture)
    lecture.write_bytes(b"modified content")
    h2 = wiki_guard.file_hash(lecture)
    assert h1 != h2


def test_cache_roundtrip(tmp_path):
    """Save and load cache preserves data."""
    raw_dir, wiki_dir, lecture = setup_test_env(tmp_path)
    import importlib
    import wiki_guard
    importlib.reload(wiki_guard)
    wiki_guard.ROOT = tmp_path
    wiki_guard.CACHE_FILE = tmp_path / "wiki" / ".ingest-cache.json"

    cache = {"raw/bio/lecture1.pdf": {"sha256": "abc123", "last_ingested": "2026-04-07"}}
    wiki_guard.save_cache(cache)
    loaded = wiki_guard.load_cache()
    assert loaded == cache


def test_cache_check_new_file(tmp_path, capsys):
    """New files show as needing ingest."""
    raw_dir, wiki_dir, lecture = setup_test_env(tmp_path)
    import importlib
    import wiki_guard
    importlib.reload(wiki_guard)
    wiki_guard.ROOT = tmp_path
    wiki_guard.RAW_DIR = tmp_path / "raw"
    wiki_guard.WIKI_DIR = tmp_path / "wiki"
    wiki_guard.CACHE_FILE = tmp_path / "wiki" / ".ingest-cache.json"

    wiki_guard.cache_check()
    captured = capsys.readouterr()
    assert "New files: 1" in captured.out
    assert "lecture1.pdf" in captured.out


def test_cache_check_unchanged(tmp_path, capsys):
    """Cached files show as unchanged."""
    raw_dir, wiki_dir, lecture = setup_test_env(tmp_path)
    import importlib
    import wiki_guard
    importlib.reload(wiki_guard)
    wiki_guard.ROOT = tmp_path
    wiki_guard.RAW_DIR = tmp_path / "raw"
    wiki_guard.WIKI_DIR = tmp_path / "wiki"
    wiki_guard.CACHE_FILE = tmp_path / "wiki" / ".ingest-cache.json"

    # Pre-populate cache
    h = wiki_guard.file_hash(lecture)
    cache = {str(lecture.relative_to(tmp_path)): {"sha256": h, "last_ingested": "2026-04-07"}}
    wiki_guard.save_cache(cache)

    wiki_guard.cache_check()
    captured = capsys.readouterr()
    assert "Unchanged (skip): 1" in captured.out
    assert "Nothing to ingest" in captured.out


def test_cache_check_changed_file(tmp_path, capsys):
    """Modified files show as needing re-ingest."""
    raw_dir, wiki_dir, lecture = setup_test_env(tmp_path)
    import importlib
    import wiki_guard
    importlib.reload(wiki_guard)
    wiki_guard.ROOT = tmp_path
    wiki_guard.RAW_DIR = tmp_path / "raw"
    wiki_guard.WIKI_DIR = tmp_path / "wiki"
    wiki_guard.CACHE_FILE = tmp_path / "wiki" / ".ingest-cache.json"

    # Cache with old hash
    cache = {str(lecture.relative_to(tmp_path)): {"sha256": "old_hash", "last_ingested": "2026-04-06"}}
    wiki_guard.save_cache(cache)

    wiki_guard.cache_check()
    captured = capsys.readouterr()
    assert "Changed files: 1" in captured.out
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `cd /Users/fisher/Documents/GitHub2026/school && python3 -m pytest tests/test_wiki_guard.py -v`
Expected: FAIL — `ModuleNotFoundError: No module named 'wiki_guard'`

- [ ] **Step 3: Write cache module in wiki_guard.py**

```python
#!/usr/bin/env python3
"""wiki_guard.py — Programmatic guardrails for the School PKM Wiki.

Uses only Python stdlib — no pip install required.

Usage:
    python3 wiki_guard.py cache-check              # Show new/changed files in raw/
    python3 wiki_guard.py cache-update <file>       # Record a file as ingested
    python3 wiki_guard.py slug-check <slug>         # Check slug against registry
    python3 wiki_guard.py slug-register <slug> <title>  # Register a new slug
    python3 wiki_guard.py validate [file]           # Validate wiki page frontmatter
    python3 wiki_guard.py lint-quick                # Fast structural check
    python3 wiki_guard.py init                      # Build registry from existing wiki
"""

import hashlib
import json
import re
import sys
from datetime import date
from difflib import SequenceMatcher
from pathlib import Path

ROOT = Path(__file__).parent
RAW_DIR = ROOT / "raw"
WIKI_DIR = ROOT / "wiki"
CACHE_FILE = WIKI_DIR / ".ingest-cache.json"
SLUGS_FILE = WIKI_DIR / ".slugs.json"


# --- Cache ---

def file_hash(path: Path) -> str:
    """SHA256 of file contents."""
    return hashlib.sha256(path.read_bytes()).hexdigest()


def load_cache() -> dict:
    if CACHE_FILE.exists():
        return json.loads(CACHE_FILE.read_text())
    return {}


def save_cache(cache: dict) -> None:
    CACHE_FILE.write_text(json.dumps(cache, indent=2, sort_keys=True))


def cache_check() -> None:
    """Compare raw/ files against cache. Print new/changed/unchanged."""
    cache = load_cache()
    new_files = []
    changed_files = []
    unchanged = 0

    for raw_file in sorted(RAW_DIR.rglob("*")):
        if raw_file.is_dir() or raw_file.name.startswith("."):
            continue
        rel = str(raw_file.relative_to(ROOT))
        current_hash = file_hash(raw_file)

        if rel not in cache:
            new_files.append(rel)
        elif cache[rel]["sha256"] != current_hash:
            changed_files.append(rel)
        else:
            unchanged += 1

    print("=== Ingest Cache Check ===")
    print(f"Unchanged (skip): {unchanged}")
    print(f"New files: {len(new_files)}")
    print(f"Changed files: {len(changed_files)}")
    print()

    if new_files:
        print("NEW (needs ingest):")
        for f in new_files:
            print(f"  {f}")
    if changed_files:
        print("CHANGED (needs re-ingest):")
        for f in changed_files:
            print(f"  {f}")
    if not new_files and not changed_files:
        print("All files up to date. Nothing to ingest.")


def cache_update(filepath: str) -> None:
    """Mark a file as ingested."""
    path = Path(filepath)
    if not path.is_absolute():
        path = ROOT / path
    if not path.exists():
        print(f"ERROR: File not found: {path}", file=sys.stderr)
        sys.exit(1)

    cache = load_cache()
    rel = str(path.relative_to(ROOT))
    cache[rel] = {"sha256": file_hash(path), "last_ingested": date.today().isoformat()}
    save_cache(cache)
    print(f"Cached: {rel}")
```

- [ ] **Step 4: Run cache tests to verify they pass**

Run: `cd /Users/fisher/Documents/GitHub2026/school && python3 -m pytest tests/test_wiki_guard.py -v -k cache`
Expected: All 5 cache tests PASS

- [ ] **Step 5: Commit**

```bash
git add wiki_guard.py tests/test_wiki_guard.py
git commit -m "feat: add wiki_guard cache module — SHA256 ingest caching"
```

---

## Task 2: Slug registry module

**Files:**
- Modify: `wiki_guard.py` (add slug functions)
- Modify: `tests/test_wiki_guard.py` (add slug tests)

- [ ] **Step 1: Add slug tests**

Append to `tests/test_wiki_guard.py`:

```python
# --- Slug tests ---

def test_normalize_slug_basic():
    import importlib
    import wiki_guard
    importlib.reload(wiki_guard)

    assert wiki_guard.normalize_slug("Retina") == "retina"
    assert wiki_guard.normalize_slug("Action Potential") == "action_potential"
    assert wiki_guard.normalize_slug("V1 (Primary Visual Cortex)") == "v1_primary_visual_cortex"


def test_normalize_slug_strips_junk():
    import importlib
    import wiki_guard
    importlib.reload(wiki_guard)

    assert wiki_guard.normalize_slug("  __retina__  ") == "retina"
    assert wiki_guard.normalize_slug("pain & modulation!") == "pain_modulation"


def test_find_similar_slugs(tmp_path):
    import importlib
    import wiki_guard
    importlib.reload(wiki_guard)

    slugs = {
        "retina": "Retina",
        "retinal_ganglion_cells": "Retinal Ganglion Cells",
        "hippocampus": "Hippocampus",
    }
    similar = wiki_guard.find_similar_slugs("retina_circuit", slugs, threshold=0.65)
    # "retina" should match (shares prefix)
    assert any(s[0] == "retina" for s in similar)
    # "hippocampus" should NOT match
    assert not any(s[0] == "hippocampus" for s in similar)


def test_slug_check_exact_match(tmp_path, capsys):
    import importlib
    import wiki_guard
    importlib.reload(wiki_guard)
    wiki_guard.SLUGS_FILE = tmp_path / ".slugs.json"

    # Pre-populate
    wiki_guard.save_slugs({"retina": "Retina"})
    wiki_guard.slug_check("retina")
    captured = capsys.readouterr()
    assert "EXACT MATCH" in captured.out
    assert "Do NOT create a new one" in captured.out


def test_slug_check_similar(tmp_path, capsys):
    import importlib
    import wiki_guard
    importlib.reload(wiki_guard)
    wiki_guard.SLUGS_FILE = tmp_path / ".slugs.json"

    wiki_guard.save_slugs({"retina": "Retina"})
    wiki_guard.slug_check("retinal")
    captured = capsys.readouterr()
    assert "similar slugs" in captured.out


def test_slug_check_new(tmp_path, capsys):
    import importlib
    import wiki_guard
    importlib.reload(wiki_guard)
    wiki_guard.SLUGS_FILE = tmp_path / ".slugs.json"

    wiki_guard.save_slugs({"retina": "Retina"})
    wiki_guard.slug_check("hippocampus")
    captured = capsys.readouterr()
    assert "NEW SLUG" in captured.out


def test_slug_register(tmp_path, capsys):
    import importlib
    import wiki_guard
    importlib.reload(wiki_guard)
    wiki_guard.SLUGS_FILE = tmp_path / ".slugs.json"

    wiki_guard.save_slugs({})
    wiki_guard.slug_register("retina", "Retina")
    slugs = wiki_guard.load_slugs()
    assert "retina" in slugs
    assert slugs["retina"] == "Retina"


def test_slug_registry_roundtrip(tmp_path):
    import importlib
    import wiki_guard
    importlib.reload(wiki_guard)
    wiki_guard.SLUGS_FILE = tmp_path / ".slugs.json"

    data = {"retina": "Retina", "v1": "V1 Primary Visual Cortex"}
    wiki_guard.save_slugs(data)
    loaded = wiki_guard.load_slugs()
    assert loaded == data
```

- [ ] **Step 2: Run slug tests to verify they fail**

Run: `cd /Users/fisher/Documents/GitHub2026/school && python3 -m pytest tests/test_wiki_guard.py -v -k slug`
Expected: FAIL — `AttributeError: module 'wiki_guard' has no attribute 'normalize_slug'`

- [ ] **Step 3: Add slug functions to wiki_guard.py**

Append after the cache section in `wiki_guard.py`:

```python
# --- Slug Registry ---

def load_slugs() -> dict:
    if SLUGS_FILE.exists():
        return json.loads(SLUGS_FILE.read_text())
    return {}


def save_slugs(slugs: dict) -> None:
    SLUGS_FILE.write_text(json.dumps(slugs, indent=2, sort_keys=True))


def normalize_slug(name: str) -> str:
    """Convert a concept name to a deterministic slug."""
    cleaned = re.sub(r"[^a-zA-Z0-9]+", "_", name.strip())
    return cleaned.strip("_").lower()


def find_similar_slugs(candidate: str, slugs: dict, threshold: float = 0.75) -> list:
    """Find slugs similar to candidate using SequenceMatcher."""
    similar = []
    for existing_slug in slugs:
        ratio = SequenceMatcher(None, candidate, existing_slug).ratio()
        if ratio >= threshold and candidate != existing_slug:
            similar.append((existing_slug, slugs[existing_slug], round(ratio, 2)))
    return sorted(similar, key=lambda x: -x[2])


def slug_check(slug: str) -> None:
    """Check if slug exists or has near-duplicates."""
    slugs = load_slugs()
    normalized = normalize_slug(slug)

    if normalized in slugs:
        print(f"EXACT MATCH: '{normalized}' → {slugs[normalized]}")
        print("Use the existing page. Do NOT create a new one.")
        return

    similar = find_similar_slugs(normalized, slugs)
    if similar:
        print(f"NO EXACT MATCH for '{normalized}', but found similar slugs:")
        for s, title, ratio in similar:
            print(f"  {s} ({title}) — similarity: {ratio}")
        print("Consider updating the existing page instead of creating a new one.")
    else:
        print(f"NEW SLUG: '{normalized}' has no matches. Safe to create.")


def slug_register(slug: str, title: str) -> None:
    """Register a new slug in the registry."""
    slugs = load_slugs()
    normalized = normalize_slug(slug)

    similar = find_similar_slugs(normalized, slugs)
    if similar:
        print(f"WARNING: Similar slugs exist:")
        for s, t, ratio in similar:
            print(f"  {s} ({t}) — similarity: {ratio}")
        print(f"Registering '{normalized}' anyway.")

    slugs[normalized] = title
    save_slugs(slugs)
    print(f"Registered: {normalized} → {title}")
```

- [ ] **Step 4: Run slug tests to verify they pass**

Run: `cd /Users/fisher/Documents/GitHub2026/school && python3 -m pytest tests/test_wiki_guard.py -v -k slug`
Expected: All 7 slug tests PASS

- [ ] **Step 5: Commit**

```bash
git add wiki_guard.py tests/test_wiki_guard.py
git commit -m "feat: add slug registry — deterministic naming + near-duplicate detection"
```

---

## Task 3: Validation module

**Files:**
- Modify: `wiki_guard.py` (add validate functions)
- Modify: `tests/test_wiki_guard.py` (add validation tests)

- [ ] **Step 1: Add validation tests**

Append to `tests/test_wiki_guard.py`:

```python
# --- Validation tests ---

def test_parse_frontmatter_valid():
    import importlib
    import wiki_guard
    importlib.reload(wiki_guard)

    content = """---
title: Retina
course: neu
tags: [vision, retina]
sources: [lecture4.pdf]
confidence: low
last_updated: 2026-04-06
---

Body content here.
"""
    fm = wiki_guard.parse_frontmatter(content)
    assert fm is not None
    assert fm["title"] == "Retina"
    assert fm["course"] == "neu"
    assert fm["confidence"] == "low"


def test_parse_frontmatter_missing():
    import importlib
    import wiki_guard
    importlib.reload(wiki_guard)

    content = "No frontmatter here, just markdown."
    fm = wiki_guard.parse_frontmatter(content)
    assert fm is None


def test_validate_file_good(tmp_path):
    import importlib
    import wiki_guard
    importlib.reload(wiki_guard)
    wiki_guard.SLUGS_FILE = tmp_path / ".slugs.json"
    wiki_guard.save_slugs({"retina": "Retina"})

    page = tmp_path / "retina.md"
    page.write_text("""---
title: Retina
course: neu
tags: [vision]
sources: [lecture4.pdf]
confidence: low
last_updated: 2026-04-06
---

<!-- source: EXTRACTED from "lecture4.pdf" -->
The retina converts light to electrical signals.
""")
    errors = wiki_guard.validate_file(page)
    assert errors == []


def test_validate_file_missing_frontmatter(tmp_path):
    import importlib
    import wiki_guard
    importlib.reload(wiki_guard)
    wiki_guard.SLUGS_FILE = tmp_path / ".slugs.json"

    page = tmp_path / "retina.md"
    page.write_text("Just some text, no frontmatter.")
    errors = wiki_guard.validate_file(page)
    assert any("Missing YAML frontmatter" in e for e in errors)


def test_validate_file_missing_fields(tmp_path):
    import importlib
    import wiki_guard
    importlib.reload(wiki_guard)
    wiki_guard.SLUGS_FILE = tmp_path / ".slugs.json"

    page = tmp_path / "retina.md"
    page.write_text("""---
title: Retina
---

Some content.
""")
    errors = wiki_guard.validate_file(page)
    assert any("course" in e for e in errors)
    assert any("confidence" in e for e in errors)


def test_validate_file_bad_confidence(tmp_path):
    import importlib
    import wiki_guard
    importlib.reload(wiki_guard)
    wiki_guard.SLUGS_FILE = tmp_path / ".slugs.json"
    wiki_guard.save_slugs({"retina": "Retina"})

    page = tmp_path / "retina.md"
    page.write_text("""---
title: Retina
course: neu
tags: [vision]
sources: [lecture4.pdf]
confidence: very-high
last_updated: 2026-04-06
---

<!-- source: EXTRACTED from "lecture4.pdf" -->
Content.
""")
    errors = wiki_guard.validate_file(page)
    assert any("Invalid confidence" in e for e in errors)


def test_validate_file_missing_provenance(tmp_path):
    import importlib
    import wiki_guard
    importlib.reload(wiki_guard)
    wiki_guard.SLUGS_FILE = tmp_path / ".slugs.json"
    wiki_guard.save_slugs({"retina": "Retina"})

    page = tmp_path / "retina.md"
    page.write_text("""---
title: Retina
course: neu
tags: [vision]
sources: [lecture4.pdf]
confidence: low
last_updated: 2026-04-06
---

The retina converts light to electrical signals. This is a long enough body
that provenance labels should be present but they are missing from this page.
""")
    errors = wiki_guard.validate_file(page)
    assert any("provenance" in e.lower() for e in errors)


def test_validate_file_unregistered_slug(tmp_path):
    import importlib
    import wiki_guard
    importlib.reload(wiki_guard)
    wiki_guard.SLUGS_FILE = tmp_path / ".slugs.json"
    wiki_guard.save_slugs({})  # empty registry

    page = tmp_path / "retina.md"
    page.write_text("""---
title: Retina
course: neu
tags: [vision]
sources: [lecture4.pdf]
confidence: low
last_updated: 2026-04-06
---

<!-- source: EXTRACTED from "lecture4.pdf" -->
Content.
""")
    errors = wiki_guard.validate_file(page)
    assert any("not in registry" in e for e in errors)
```

- [ ] **Step 2: Run validation tests to verify they fail**

Run: `cd /Users/fisher/Documents/GitHub2026/school && python3 -m pytest tests/test_wiki_guard.py -v -k validate`
Expected: FAIL — `AttributeError: module 'wiki_guard' has no attribute 'parse_frontmatter'`

- [ ] **Step 3: Add validation functions to wiki_guard.py**

Append after slug section in `wiki_guard.py`:

```python
# --- Validation ---

REQUIRED_FRONTMATTER = {"title", "course", "tags", "sources", "confidence", "last_updated"}
VALID_CONFIDENCE = {"low", "medium", "high"}


def parse_frontmatter(content: str) -> dict | None:
    """Extract YAML frontmatter from markdown. Simple key:value parsing, no PyYAML."""
    if not content.startswith("---"):
        return None
    end = content.find("---", 3)
    if end == -1:
        return None
    fm = {}
    for line in content[3:end].strip().split("\n"):
        if ":" in line:
            key, _, val = line.partition(":")
            fm[key.strip()] = val.strip()
    return fm


def validate_file(filepath: Path) -> list[str]:
    """Validate a single wiki page. Returns list of error strings."""
    errors = []
    content = filepath.read_text()

    fm = parse_frontmatter(content)
    if fm is None:
        errors.append("Missing YAML frontmatter")
        return errors

    for field in REQUIRED_FRONTMATTER:
        if field not in fm:
            errors.append(f"Missing frontmatter field: {field}")

    if "confidence" in fm and fm["confidence"] not in VALID_CONFIDENCE:
        errors.append(f"Invalid confidence: '{fm['confidence']}' (must be low|medium|high)")

    expected_slug = filepath.stem
    slugs = load_slugs()
    if expected_slug not in slugs and expected_slug not in ("index", "log", "gaps"):
        errors.append(f"Slug '{expected_slug}' not in registry (.slugs.json)")

    body = content[content.find("---", 3) + 3:] if "---" in content[3:] else content
    if "<!-- source:" not in body and len(body.strip()) > 100:
        errors.append("No provenance labels (<!-- source: EXTRACTED/INFERRED -->) found")

    return errors


def validate(filepath: str | None = None) -> None:
    """Validate one or all wiki pages. Prints results, exits 1 on errors."""
    if filepath:
        path = Path(filepath)
        if not path.is_absolute():
            path = ROOT / path
        errors = validate_file(path)
        if errors:
            print(f"FAIL: {path.name}")
            for e in errors:
                print(f"  ✗ {e}")
            sys.exit(1)
        else:
            print(f"PASS: {path.name}")
        return

    total_errors = 0
    files_checked = 0
    skip = {"index.md", "log.md", "gaps.md"}

    for md in sorted(WIKI_DIR.rglob("*.md")):
        if md.name in skip or md.name.startswith("."):
            continue
        files_checked += 1
        errors = validate_file(md)
        if errors:
            print(f"FAIL: {md.relative_to(WIKI_DIR)}")
            for e in errors:
                print(f"  ✗ {e}")
            total_errors += len(errors)

    print(f"\n=== Validation Summary ===")
    print(f"Files checked: {files_checked}")
    print(f"Total errors: {total_errors}")
    if total_errors > 0:
        sys.exit(1)
```

- [ ] **Step 4: Run validation tests to verify they pass**

Run: `cd /Users/fisher/Documents/GitHub2026/school && python3 -m pytest tests/test_wiki_guard.py -v -k validate`
Expected: All 6 validation tests PASS

- [ ] **Step 5: Commit**

```bash
git add wiki_guard.py tests/test_wiki_guard.py
git commit -m "feat: add frontmatter validation — required fields, confidence, provenance labels"
```

---

## Task 4: Lint-quick + init + CLI

**Files:**
- Modify: `wiki_guard.py` (add lint_quick, init, CLI main)
- Modify: `tests/test_wiki_guard.py` (add lint + init tests)

- [ ] **Step 1: Add lint and init tests**

Append to `tests/test_wiki_guard.py`:

```python
# --- Lint tests ---

def test_lint_quick_broken_link(tmp_path, capsys):
    import importlib
    import wiki_guard
    importlib.reload(wiki_guard)
    wiki_guard.WIKI_DIR = tmp_path
    wiki_guard.SLUGS_FILE = tmp_path / ".slugs.json"
    wiki_guard.save_slugs({"retina": "Retina"})

    page = tmp_path / "retina.md"
    page.write_text("""---
title: Retina
---

See also [[nonexistent_page]] for details.
""")
    wiki_guard.lint_quick()
    captured = capsys.readouterr()
    assert "BROKEN LINKS" in captured.out
    assert "nonexistent_page" in captured.out


def test_lint_quick_near_duplicate(tmp_path, capsys):
    import importlib
    import wiki_guard
    importlib.reload(wiki_guard)
    wiki_guard.WIKI_DIR = tmp_path
    wiki_guard.SLUGS_FILE = tmp_path / ".slugs.json"

    (tmp_path / "retina.md").write_text("---\ntitle: Retina\n---\nContent")
    (tmp_path / "retinal.md").write_text("---\ntitle: Retinal\n---\nContent")

    wiki_guard.lint_quick()
    captured = capsys.readouterr()
    assert "NEAR-DUPLICATE" in captured.out


def test_lint_quick_orphan(tmp_path, capsys):
    import importlib
    import wiki_guard
    importlib.reload(wiki_guard)
    wiki_guard.WIKI_DIR = tmp_path
    wiki_guard.SLUGS_FILE = tmp_path / ".slugs.json"

    (tmp_path / "retina.md").write_text("---\ntitle: Retina\n---\nSee [[lgn]]")
    (tmp_path / "lgn.md").write_text("---\ntitle: LGN\n---\nSee [[retina]]")
    (tmp_path / "orphan.md").write_text("---\ntitle: Orphan\n---\nNo links here")

    wiki_guard.lint_quick()
    captured = capsys.readouterr()
    assert "ORPHAN" in captured.out
    assert "orphan" in captured.out


# --- Init tests ---

def test_init_builds_registry(tmp_path, capsys):
    import importlib
    import wiki_guard
    importlib.reload(wiki_guard)
    wiki_guard.ROOT = tmp_path
    wiki_guard.RAW_DIR = tmp_path / "raw"
    wiki_guard.WIKI_DIR = tmp_path / "wiki"
    wiki_guard.CACHE_FILE = tmp_path / "wiki" / ".ingest-cache.json"
    wiki_guard.SLUGS_FILE = tmp_path / "wiki" / ".slugs.json"

    # Create wiki structure
    wiki_dir = tmp_path / "wiki" / "bio"
    wiki_dir.mkdir(parents=True)
    raw_dir = tmp_path / "raw" / "bio"
    raw_dir.mkdir(parents=True)

    (wiki_dir / "retina.md").write_text("---\ntitle: Retina\n---\nContent")
    (wiki_dir / "lgn.md").write_text("---\ntitle: LGN\n---\nContent")
    (raw_dir / "lecture1.pdf").write_bytes(b"fake pdf")

    wiki_guard.init()
    captured = capsys.readouterr()

    slugs = wiki_guard.load_slugs()
    assert "retina" in slugs
    assert "lgn" in slugs
    assert "Slug registry: 2 total" in captured.out

    cache = wiki_guard.load_cache()
    assert any("lecture1.pdf" in k for k in cache)
```

- [ ] **Step 2: Run tests to verify they fail**

Run: `cd /Users/fisher/Documents/GitHub2026/school && python3 -m pytest tests/test_wiki_guard.py -v -k "lint or init"`
Expected: FAIL — `AttributeError: module 'wiki_guard' has no attribute 'lint_quick'`

- [ ] **Step 3: Add lint_quick, init, and CLI to wiki_guard.py**

Append after validation section:

```python
# --- Lint Quick ---

def lint_quick() -> None:
    """Fast structural check: broken links, orphans, near-duplicate slugs."""
    slugs = load_slugs()
    all_pages = set()
    links_found = {}
    inbound = {}

    for md in WIKI_DIR.rglob("*.md"):
        if md.name.startswith(".") or md.name in ("index.md", "log.md", "gaps.md"):
            continue
        slug = md.stem
        all_pages.add(slug)

        content = md.read_text()
        wiki_links = set(re.findall(r"\[\[([^\]]+)\]\]", content))
        links_found[slug] = wiki_links
        for link in wiki_links:
            inbound.setdefault(link, set()).add(slug)

    broken = []
    for page, links in links_found.items():
        for link in links:
            if link not in all_pages:
                broken.append((page, link))

    orphans = [p for p in all_pages if p not in inbound]

    slug_list = sorted(all_pages)
    near_dupes = []
    for i, s1 in enumerate(slug_list):
        for s2 in slug_list[i + 1:]:
            if SequenceMatcher(None, s1, s2).ratio() >= 0.80:
                near_dupes.append((s1, s2, round(SequenceMatcher(None, s1, s2).ratio(), 2)))

    unregistered = [p for p in all_pages if p not in slugs]

    print("=== Lint Quick ===")
    print(f"Pages scanned: {len(all_pages)}")

    if broken:
        print(f"\nBROKEN LINKS ({len(broken)}):")
        for page, link in broken:
            print(f"  {page} → [[{link}]] (target missing)")

    if orphans:
        print(f"\nORPHAN PAGES ({len(orphans)}):")
        for p in sorted(orphans):
            print(f"  {p}")

    if near_dupes:
        print(f"\nNEAR-DUPLICATE SLUGS ({len(near_dupes)}):")
        for s1, s2, ratio in near_dupes:
            print(f"  {s1} ↔ {s2} (similarity: {ratio})")

    if unregistered:
        print(f"\nUNREGISTERED SLUGS ({len(unregistered)}):")
        for p in sorted(unregistered):
            print(f"  {p}")

    total = len(broken) + len(orphans) + len(near_dupes) + len(unregistered)
    print(f"\nTotal issues: {total}")


# --- Init ---

def init() -> None:
    """Build slug registry + ingest cache from existing wiki and raw/ files."""
    slugs = load_slugs()
    new_slugs = 0

    for md in sorted(WIKI_DIR.rglob("*.md")):
        if md.name.startswith(".") or md.name in ("index.md", "log.md", "gaps.md"):
            continue
        slug = md.stem
        if slug not in slugs:
            content = md.read_text()
            fm = parse_frontmatter(content)
            title = fm.get("title", slug.replace("_", " ").title()) if fm else slug.replace("_", " ").title()
            slugs[slug] = title
            new_slugs += 1

    save_slugs(slugs)
    print(f"Slug registry: {len(slugs)} total ({new_slugs} newly registered)")

    cache = load_cache()
    new_cached = 0
    for raw_file in sorted(RAW_DIR.rglob("*")):
        if raw_file.is_dir() or raw_file.name.startswith("."):
            continue
        rel = str(raw_file.relative_to(ROOT))
        if rel not in cache:
            cache[rel] = {"sha256": file_hash(raw_file), "last_ingested": date.today().isoformat()}
            new_cached += 1

    save_cache(cache)
    print(f"Ingest cache: {len(cache)} total ({new_cached} newly cached)")


# --- CLI ---

def main():
    if len(sys.argv) < 2:
        print(__doc__)
        sys.exit(0)

    cmd = sys.argv[1]

    if cmd == "cache-check":
        cache_check()
    elif cmd == "cache-update":
        if len(sys.argv) < 3:
            print("Usage: wiki_guard.py cache-update <file>", file=sys.stderr)
            sys.exit(1)
        cache_update(sys.argv[2])
    elif cmd == "slug-check":
        if len(sys.argv) < 3:
            print("Usage: wiki_guard.py slug-check <slug>", file=sys.stderr)
            sys.exit(1)
        slug_check(sys.argv[2])
    elif cmd == "slug-register":
        if len(sys.argv) < 4:
            print("Usage: wiki_guard.py slug-register <slug> <title>", file=sys.stderr)
            sys.exit(1)
        slug_register(sys.argv[2], " ".join(sys.argv[3:]))
    elif cmd == "validate":
        validate(sys.argv[2] if len(sys.argv) > 2 else None)
    elif cmd == "lint-quick":
        lint_quick()
    elif cmd == "init":
        init()
    else:
        print(f"Unknown command: {cmd}", file=sys.stderr)
        print(__doc__)
        sys.exit(1)


if __name__ == "__main__":
    main()
```

- [ ] **Step 4: Run all tests to verify they pass**

Run: `cd /Users/fisher/Documents/GitHub2026/school && python3 -m pytest tests/test_wiki_guard.py -v`
Expected: All 19 tests PASS

- [ ] **Step 5: Run wiki_guard.py init on the real wiki to verify**

Run: `cd /Users/fisher/Documents/GitHub2026/school && python3 wiki_guard.py init`
Expected output:
```
Slug registry: ~53 total (53 newly registered)
Ingest cache: ~46 total (46 newly cached)
```

- [ ] **Step 6: Run lint-quick on the real wiki to verify**

Run: `cd /Users/fisher/Documents/GitHub2026/school && python3 wiki_guard.py lint-quick`
Expected: Report showing broken links, orphans, near-duplicates (actual numbers from existing wiki)

- [ ] **Step 7: Commit**

```bash
git add wiki_guard.py tests/test_wiki_guard.py wiki/.slugs.json wiki/.ingest-cache.json
git commit -m "feat: add lint-quick, init, and CLI — wiki_guard.py complete"
```

---

## Task 5: CLAUDE.md updates

**Files:**
- Modify: `CLAUDE.md`

This task updates CLAUDE.md with: course auto-detection, provenance labels, slug rules, visuals convention, guardrail references, and removes cross-ingest. No code — pure prompt edits.

- [ ] **Step 1: Add guardrails section after Directory Rules**

Insert after the `## Directory Rules` section (after line 28):

```markdown
## Guardrails — wiki_guard.py

This repo includes `wiki_guard.py` (Python stdlib, no dependencies) for programmatic enforcement.
The LLM must use these tools — they are not optional.

**Before creating any new wiki page:**
1. Run `python3 wiki_guard.py slug-check <proposed-slug>`
2. If EXACT MATCH → update the existing page, do not create a new one
3. If SIMILAR MATCH → strongly prefer updating the existing page
4. If NEW SLUG → run `python3 wiki_guard.py slug-register <slug> "<Title>"` after creating the page

**After every /ingest session:**
1. Run `python3 wiki_guard.py cache-update <raw-file>` for each processed file
2. Run `python3 wiki_guard.py validate` to check all pages

**Before /ingest (when processing multiple files):**
1. Run `python3 wiki_guard.py cache-check` to see which files are new/changed
2. Only process files listed as NEW or CHANGED

**Periodically (and during /lint):**
1. Run `python3 wiki_guard.py lint-quick` for fast structural check
```

- [ ] **Step 2: Update Wiki Page Format — add provenance labels + course auto-detect**

Replace the `course: neu | cs189 | shared` line in frontmatter with:
```yaml
course: <auto-detected from raw/ subdirectory name>
```

Add after the "Common mistakes" body section:
```markdown
7. **Provenance** — every factual claim tagged with an HTML comment:
   - `<!-- source: EXTRACTED from "filename.pdf", slide/page N -->` — directly stated in source
   - `<!-- source: INFERRED — synthesized across Source1 + Source2 -->` — LLM synthesis
   These are invisible in Obsidian/Notion but searchable and auditable.
```

- [ ] **Step 3: Update /ingest — add cache check, slug registration, provenance**

In the `/ingest` Steps section, insert before step 1:
```markdown
0. Run `python3 wiki_guard.py cache-check` — only process files listed as NEW or CHANGED. Skip unchanged files.
```

After step 3, add:
```markdown
   - Before creating a new page: run `python3 wiki_guard.py slug-check <slug>`. Follow its guidance.
   - After creating a new page: run `python3 wiki_guard.py slug-register <slug> "<Title>"`
   - Tag every factual claim with provenance: `<!-- source: EXTRACTED from "<filename>" -->` or `<!-- source: INFERRED -->`
```

After step 6 (log), add:
```markdown
8. Run `python3 wiki_guard.py cache-update <raw-file>` for each file processed
9. Run `python3 wiki_guard.py validate` to verify all pages pass checks
```

- [ ] **Step 4: Add course auto-detection rule**

Replace the Web Clipper workflow paragraph at end of /ingest with:
```markdown
**Course auto-detection:** Detect courses from `raw/` subdirectories. Each subdirectory under `raw/` is a course. Create corresponding `wiki/<course>/` directories. Do not hardcode course names.

**Web Clipper workflow:** Articles clipped via Obsidian Web Clipper land as `.md` files. Move them to `raw/<course>/` before ingesting. Treat them like any other source.
```

- [ ] **Step 5: Add visuals convention to /explain**

After step 5 in `/explain` ("Update the concept page's Common mistakes section"), add:
```markdown
6. If a visual SVG/HTML diagram was generated, save it as a standalone HTML file:
   `wiki/visuals/<concept-slug>.html`
   The file must be self-contained (inline CSS/SVG, no external dependencies).
   Use Notion-style light theme (white/light gray background, clean lines, pastel accents).
```

- [ ] **Step 6: Add slug rules section**

Add a new section after the `## gaps.md Entry Format` section:

```markdown
## Slug Convention

When naming wiki page files, follow these rules strictly:

1. **Shortest unambiguous noun**: `retina` not `retina_processing_overview`
2. **Singular form**: `retina` not `retinas`
3. **Underscores for multi-word**: `action_potential`, `receptive_field`
4. **No verbs or adjectives** unless part of the canonical name: `hebbian_learning` (yes), `important_retina_facts` (no)
5. **Always check registry first**: run `python3 wiki_guard.py slug-check <slug>` before creating any page
6. **Register after creating**: run `python3 wiki_guard.py slug-register <slug> "<Title>"` after creating a new page
```

- [ ] **Step 7: Remove hardcoded course names**

Search CLAUDE.md for all instances of `neu`, `cs189`, `raw/neu/`, `wiki/neu/` and replace with generic forms:
- `wiki/neu/` → `wiki/<course>/`
- `raw/neu/` → `raw/<course>/`
- `course: neu | cs189 | shared` → `course: <auto-detected from raw/ subdirectory>`
- `raw/cs189/` → `raw/<course>/`
- Keep `wiki/shared/` as-is (it's a real convention)

- [ ] **Step 8: Verify CLAUDE.md is valid**

Run: Read the modified CLAUDE.md end-to-end and verify:
- No broken markdown
- No remaining hardcoded `neu` or `cs189` references (except in examples that explicitly say "e.g.")
- All 9 slash commands still present
- New guardrails section is referenced consistently

- [ ] **Step 9: Commit**

```bash
git add CLAUDE.md
git commit -m "feat: update CLAUDE.md — course auto-detect, provenance labels, slug rules, guardrails"
```

---

## Task 6: Claude Code hooks configuration

**Files:**
- Modify: `.claude/settings.local.json`

- [ ] **Step 1: Read current settings**

Run: `cat .claude/settings.local.json` to see existing hook configuration.

- [ ] **Step 2: Add PostToolUse hook for wiki page validation**

Add to the hooks section in `.claude/settings.local.json`:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Write|Edit",
        "command": "if echo \"$TOOL_INPUT\" | grep -q 'wiki/.*\\.md'; then python3 wiki_guard.py validate \"$(echo \"$TOOL_INPUT\" | grep -o 'wiki/[^ ]*\\.md')\"; fi"
      }
    ]
  }
}
```

Note: The exact hook format depends on what's already in settings.local.json. Merge with existing hooks rather than overwriting.

- [ ] **Step 3: Test the hook**

Create a test file and verify the hook fires:
Run: `python3 wiki_guard.py validate wiki/neu/retina.md`
Expected: Either PASS or FAIL with specific errors (validates the command works)

- [ ] **Step 4: Commit**

```bash
git add .claude/settings.local.json
git commit -m "feat: add Claude Code hook — auto-validate wiki pages on write"
```

---

## Task 7: Integration test — full round-trip

**Files:**
- No new files. This task verifies everything works together.

- [ ] **Step 1: Run init to build registry from existing wiki**

Run: `python3 wiki_guard.py init`
Expected: ~53 slugs registered, ~46 files cached

- [ ] **Step 2: Verify cache-check shows nothing to ingest**

Run: `python3 wiki_guard.py cache-check`
Expected: "All files up to date. Nothing to ingest."

- [ ] **Step 3: Verify slug-check works on existing concept**

Run: `python3 wiki_guard.py slug-check retina`
Expected: "EXACT MATCH: 'retina' → Retina"

- [ ] **Step 4: Verify slug-check catches near-duplicates**

Run: `python3 wiki_guard.py slug-check retinal`
Expected: Shows similar slugs including "retina"

- [ ] **Step 5: Run validate on all pages**

Run: `python3 wiki_guard.py validate`
Expected: Report showing which pages pass/fail. Existing pages will fail on provenance labels (expected — they were created before this feature).

- [ ] **Step 6: Run lint-quick**

Run: `python3 wiki_guard.py lint-quick`
Expected: Report with broken links, orphans, near-duplicates, unregistered slugs.

- [ ] **Step 7: Run full test suite**

Run: `python3 -m pytest tests/test_wiki_guard.py -v`
Expected: All 19 tests PASS

- [ ] **Step 8: Verify CLAUDE.md has no hardcoded course names**

Run: `grep -n 'neu\|cs189' CLAUDE.md`
Expected: Only matches in example text (e.g., "e.g., raw/neu/"), not in rules or commands.
