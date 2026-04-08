Run a wiki health check.

If wiki_guard.py exists, first run `python3 wiki_guard.py lint-quick` for fast structural issues.

Then follow the /lint instructions in CLAUDE.md exactly — check broken wikilinks, missing pages, contradictions, orphans, stale low-confidence pages, uncovered practice exam topics, near-duplicate slugs, missing provenance labels. Fix what's unambiguous, flag what needs a source.
