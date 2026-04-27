# NotebookLM + Claude Code Setup

This guide shows how to connect NotebookLM with Claude Code using the `notebooklm-py` project.

---

# Overview

This setup enables:

* NotebookLM access from Claude Code
* automated research workflows
* retrieval from NotebookLM notebooks
* future automation pipelines
* YouTube ingestion workflows

Repository used:

* https://github.com/teng-lin/notebooklm-py

---

# Step 1 — Set Up `notebooklm-py`

Give this prompt to Claude Code:

```txt
Hey I want to set up Notebook LM in Claude code.

I will use this repo:
https://github.com/teng-lin/notebooklm-py

Go in and research it then set up the dependencies:
- Python
- Chromium
- Playwright
```

Install dependencies:

```bash
# Basic installation
pip install notebooklm-py

# Install browser login support
pip install "notebooklm-py[browser]"

# Install Playwright browser
playwright install chromium
```

---

# Step 2 — Authenticate with NotebookLM

First, log in to NotebookLM in your browser.

Then run:

```bash
notebooklm login
```

This should open a browser window for authentication.

After successful login, you should see something like:

```txt
Authentication saved to:
/Users/USERNAME/.notebooklm/storage_state.json
```

---

## If `notebooklm` Command Is Not Found

Run:

```bash
source ~/.zshrc
```

Then try again:

```bash
notebooklm login
```

---

# Step 3 — Install Skills

Install the NotebookLM skill:

```bash
npx skills add teng-lin/notebooklm-py
```

---

# Step 4 — Automate YouTube Ingestion

For YouTube scraping/downloading workflows:

* https://github.com/yt-dlp/yt-dlp

Potential use cases:

* transcript extraction
* video ingestion
* automatic NotebookLM uploads
* research pipelines
* creator knowledge bases

---

# Suggested Future Workflow

```txt
YouTube Video
    ↓
yt-dlp transcript extraction
    ↓
clean + structure transcript
    ↓
upload to NotebookLM
    ↓
query from Claude Code
```

---

# Notes

Recommended future setup:

```txt
/assets
    /headshots
    /logos
    /transcripts
    /notebooks
```

Useful for:

* research systems
* personal knowledge bases
* agent memory systems
* creator knowledge archives
* AI-assisted analysis pipelines

---

# References

* notebooklm-py:
  https://github.com/teng-lin/notebooklm-py

* yt-dlp:
  https://github.com/yt-dlp/yt-dlp
