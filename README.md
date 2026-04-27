# notebooklm-setup

NotebookLM + Claude Code Setup Guide
Clone any expert's knowledge into NotebookLM and query it through Claude Code — for free, using Google's compute instead of your Claude tokens.

Prerequisites
Python 3.9+
Node.js 16+ (for Claude Code CLI)
A NotebookLM account (free at https://notebooklm.google.com)
A Claude Code account (https://claude.ai/code)
Step 1: Set up notebooklm-py
The notebooklm-py bridge automates interaction with NotebookLM via Playwright.


# Clone the repository
git clone https://github.com/dgarage/notebooklm-py.git
cd notebooklm-py

# Install Python dependencies
pip install -e .

# Install Playwright and Chromium (used by notebooklm-py)
playwright install chromium
Verify the installation:


python -c "import notebooklm_py; print(notebooklm_py.__version__)"
Step 2: Authenticate with NotebookLM
Log in to NotebookLM via the notebooklm-py CLI. This saves your session for automated queries.


notebooklm login
This opens your browser to NotebookLM's login page. Sign in with your Google account, then return to the terminal — the CLI captures your authenticated session.

Verify login:


notebooklm notebooks list
You should see a list of your existing notebooks (or an empty list if you haven't created any yet).

Step 3: Create Notebooks and Query from Claude Code
Create a notebook and populate it with your expert sources:

Option A: Via the NotebookLM Web UI (easiest)
Go to https://notebooklm.google.com
Click "New notebook"
Add sources (YouTube videos, PDFs, markdown files, Google Drive docs, web articles)
Give the notebook a memorable name (e.g., "Charles Floate SEO" or "$100M Offers")
Wait for processing (typically 1–2 minutes)
Option B: Via CLI (for batch creation)

notebooklm notebooks create --name "My Expert Notebook" \
  --sources "https://youtu.be/..." "path/to/file.pdf"
Query from Claude Code
Once your notebook is created, use Claude Code to query it:


from notebooklm_py import NotebookLM

# Initialize (uses your saved session from Step 2)
nlm = NotebookLM()

# Get your notebooks
notebooks = nlm.notebooks()
expert_nb = next(nb for nb in notebooks if "Charles Floate" in nb.name)

# Query the notebook
response = nlm.query(expert_nb.notebook_id, 
                     "What are the top 3 SEO strategies for 2026?")
print(response.answer)
Step 4: Parallel Queries with Claude Code Agents
Query multiple expert notebooks simultaneously and synthesize results:


from notebooklm_py import NotebookLM
import concurrent.futures

nlm = NotebookLM()
notebooks = nlm.notebooks()

# Define your experts
experts = {
    "Charles Floate": next(nb for nb in notebooks if "Charles Floate" in nb.name),
    "Brian Dean": next(nb for nb in notebooks if "Brian Dean" in nb.name),
    "Matt Diggity": next(nb for nb in notebooks if "Matt Diggity" in nb.name),
}

question = "What's the fastest way to get backlinks in 2026?"

# Query all experts in parallel
def query_expert(name, notebook):
    return name, nlm.query(notebook.notebook_id, question).answer

with concurrent.futures.ThreadPoolExecutor(max_workers=3) as executor:
    results = list(executor.map(lambda item: query_expert(item[0], item[1]), 
                                experts.items()))

# Synthesize answers
for expert_name, answer in results:
    print(f"\n{expert_name}:\n{answer}\n")
Use this in Claude Code to generate articles, PDFs, or social posts from synthesized expert advice.

Optional: Automate YouTube Scraping
To automatically create notebooks from YouTube playlists or channels:


# Install yt-dlp for playlist extraction
pip install yt-dlp

# Extract video URLs from a playlist
yt-dlp --flat-playlist -j "https://www.youtube.com/playlist?list=..." | \
  jq -r '.url' > urls.txt

# Create a notebook with all videos
notebooklm notebooks create --name "Playlist Notebook" \
  --sources $(cat urls.txt | tr '\n' ' ')
Or feed the URLs directly to Claude Code and batch-create notebooks.

Saving Tokens
NotebookLM runs on Google's infrastructure — you don't pay Claude tokens for RAG queries
Perfect for sourcing long videos (4+ hours) that would exhaust Claude's context window
Combine with Claude Code agents for synthesis and output generation
Cache results in your Claude Code project to avoid re-querying the same expert
Troubleshooting
"Login failed" — Clear your browser cookies and try notebooklm login again.

"Notebook not found" — Ensure the notebook name matches exactly. List available notebooks with notebooklm notebooks list.

"Playwright timeout" — The Chromium session may have stalled. Reinstall with playwright install chromium.

Rate limits — NotebookLM allows ~10 queries per minute per notebook. Space parallel queries if hitting limits.

Links
NotebookLM: https://notebooklm.google.com
Claude Code: https://claude.ai/code
notebooklm-py repo: https://github.com/dgarage/notebooklm-py
yt-dlp: https://github.com/yt-dlp/yt-dlp
