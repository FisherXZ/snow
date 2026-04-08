Process the file or folder $ARGUMENTS into the wiki.

If wiki_guard.py exists, first run `python3 wiki_guard.py cache-check` to see which files are new or changed. Only process those.

Follow the /ingest instructions in CLAUDE.md exactly — all steps including provenance labels, slug checks, log updates, and cache updates.

If no argument is provided, scan raw/ for all uningested files and process them.
