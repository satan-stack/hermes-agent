---
name: notebooklm
description: Complete API for Google NotebookLM - full programmatic access including features not in the web UI. Create notebooks, add sources, generate all artifact types, download in multiple formats. Activates on explicit /notebooklm or intent like "create a podcast about X"
version: 1.0.0
author: community
license: MIT
prerequisites:
  commands: [notebooklm]
  python: ">=3.10"
metadata:
  hermes:
    tags: [NotebookLM, Google, AI, Notes, Research, Podcast, Audio, Automation]
    related_skills: [wrapup, obsidian]
    homepage: https://github.com/teng-lin/notebooklm-py
---

# NotebookLM Automation

Complete programmatic access to Google NotebookLM—including capabilities not exposed in the web UI.
Create notebooks, add sources (URLs, YouTube, PDFs, audio, video, images), chat with content, generate
all artifact types, and download results in multiple formats.

## Installation

```bash
pip install notebooklm-py
notebooklm skill install        # installs the upstream Claude Code skill
notebooklm login                # opens browser for Google OAuth
notebooklm list                 # verify auth works
```

**From GitHub (specific release, NOT main branch):**
```bash
LATEST_TAG=$(curl -s https://api.github.com/repos/teng-lin/notebooklm-py/releases/latest | grep '"tag_name"' | cut -d'"' -f4)
pip install "git+https://github.com/teng-lin/notebooklm-py@${LATEST_TAG}"
```

## Prerequisites

**IMPORTANT:** Before using any command, authenticate first:
```bash
notebooklm login          # Opens browser for Google OAuth
notebooklm list           # Verify authentication works
```

### CI/CD, Multiple Accounts, and Parallel Agents

| Variable | Purpose |
|----------|---------|
| `NOTEBOOKLM_HOME` | Custom config directory (default: `~/.notebooklm`) |
| `NOTEBOOKLM_AUTH_JSON` | Inline auth JSON - no file writes needed |

**Parallel agents:** Use `-n <notebook_id>` / `--notebook <notebook_id>` instead of `notebooklm use`
to avoid shared context collision.

## Agent Setup Verification

```bash
notebooklm status           # → "Authenticated as: email@..."
notebooklm list --json      # → valid JSON (even if empty)
```

If either fails, run `notebooklm login`.

## When This Skill Activates

**Explicit:** User says "/notebooklm", "use notebooklm", or mentions the tool by name

**Intent detection:**
- "Create a podcast about [topic]"
- "Summarize these URLs/documents"
- "Generate a quiz from my research"
- "Turn this into an audio overview"
- "Create flashcards for studying"
- "Generate a video explainer"
- "Make an infographic"
- "Create a mind map of the concepts"
- "Download the quiz as markdown"
- "Add these sources to NotebookLM"

## Autonomy Rules

**Run automatically (no confirmation):**
- `notebooklm status / auth check / list`
- `notebooklm source list / artifact list / language list / language get`
- `notebooklm use <id>` (single-agent only — use `-n` flag in parallel workflows)
- `notebooklm create`
- `notebooklm ask "..."` (without `--save-as-note`)
- `notebooklm history` (read-only)
- `notebooklm source add`

**Ask before running:**
- `notebooklm delete` — destructive
- `notebooklm generate *` — long-running, may fail
- `notebooklm download *` — writes to filesystem
- `notebooklm artifact wait / source wait / research wait` — long-running (main conversation)
- `notebooklm ask "..." --save-as-note` / `notebooklm history --save` — writes a note

## Quick Reference

| Task | Command |
|------|---------|
| Authenticate | `notebooklm login` |
| Diagnose auth | `notebooklm auth check` |
| Full auth test | `notebooklm auth check --test` |
| List notebooks | `notebooklm list` |
| Create notebook | `notebooklm create "Title"` |
| Set context | `notebooklm use <notebook_id>` |
| Show context | `notebooklm status` |
| Add URL source | `notebooklm source add "https://..."` |
| Add file | `notebooklm source add ./file.pdf` |
| Add YouTube | `notebooklm source add "https://youtube.com/..."` |
| List sources | `notebooklm source list` |
| Delete source by ID | `notebooklm source delete <source_id>` |
| Delete source by title | `notebooklm source delete-by-title "Exact Title"` |
| Wait for source | `notebooklm source wait <source_id>` |
| Web research (fast) | `notebooklm source add-research "query"` |
| Web research (deep) | `notebooklm source add-research "query" --mode deep --no-wait` |
| Check research | `notebooklm research status` |
| Wait for research | `notebooklm research wait --import-all` |
| Chat | `notebooklm ask "question"` |
| Chat (specific sources) | `notebooklm ask "question" -s src_id1 -s src_id2` |
| Chat (with references) | `notebooklm ask "question" --json` |
| Save answer as note | `notebooklm ask "question" --save-as-note` |
| Show conversation history | `notebooklm history` |
| Save history as note | `notebooklm history --save` |
| Get source fulltext | `notebooklm source fulltext <source_id>` |
| Generate podcast | `notebooklm generate audio "instructions"` |
| Generate video | `notebooklm generate video "instructions"` |
| Generate report | `notebooklm generate report --format briefing-doc` |
| Generate quiz | `notebooklm generate quiz` |
| Check artifact status | `notebooklm artifact list` |
| Wait for completion | `notebooklm artifact wait <artifact_id>` |
| Download audio | `notebooklm download audio ./output.mp3` |
| Download video | `notebooklm download video ./output.mp4` |
| Download report | `notebooklm download report ./report.md` |
| Download quiz (markdown) | `notebooklm download quiz --format markdown quiz.md` |
| Download flashcards | `notebooklm download flashcards --format markdown cards.md` |

## Generation Types

All generate commands support `-s/--source`, `--language`, `--json`, and `--retry N`.

| Type | Command | Notable Options | Download |
|------|---------|-----------------|----------|
| Podcast | `generate audio` | `--format [deep-dive\|brief\|critique\|debate]`, `--length [short\|default\|long]` | .mp3 |
| Video | `generate video` | `--format [explainer\|brief]`, `--style [auto\|classic\|whiteboard\|...]` | .mp4 |
| Slide Deck | `generate slide-deck` | `--format [detailed\|presenter]`, `--length [default\|short]` | .pdf/.pptx |
| Report | `generate report` | `--format [briefing-doc\|study-guide\|blog-post\|custom]`, `--append "..."` | .md |
| Mind Map | `generate mind-map` | *(sync, instant)* | .json |
| Quiz | `generate quiz` | `--difficulty [easy\|medium\|hard]` | .json/.md/.html |
| Flashcards | `generate flashcards` | `--difficulty [easy\|medium\|hard]` | .json/.md/.html |
| Infographic | `generate infographic` | `--orientation`, `--style` | .png |
| Data Table | `generate data-table` | description required | .csv |

## Common Workflows

### Research to Podcast

```bash
notebooklm create "Research: [topic]"
notebooklm source add "https://url1.com"
notebooklm source add "https://url2.com"
notebooklm source list --json          # wait until all status=ready
notebooklm generate audio "Focus on [angle]"   # confirm when asked
notebooklm artifact list               # check status
notebooklm download audio ./podcast.mp3        # confirm when asked
```

### Research to Podcast (Automated via Subagent)

1. Create notebook and add sources
2. `notebooklm generate audio "..." --json` → parse `artifact_id`
3. Spawn background agent:
   ```
   Task(
     prompt="Wait for artifact {artifact_id} in notebook {notebook_id}, then download.
             notebooklm artifact wait {artifact_id} -n {notebook_id} --timeout 600
             notebooklm download audio ./podcast.mp3 -a {artifact_id} -n {notebook_id}",
     subagent_type="general-purpose"
   )
   ```

### Document Analysis

```bash
notebooklm create "Analysis: [project]"
notebooklm source add ./doc.pdf
notebooklm ask "Summarize the key points"
notebooklm ask "What are the main arguments?"
```

## Command Output Formats (`--json`)

**Create notebook:** `{"id": "abc123de-...", "title": "Research"}`

**Add source:** `{"source_id": "def456...", "title": "Example", "status": "processing"}`

**Generate artifact:** `{"task_id": "xyz789...", "status": "pending"}`

**Chat:** `{"answer": "X is...", "conversation_id": "...", "turn_number": 1, "references": [...]}`

## Error Handling

| Error | Cause | Action |
|-------|-------|--------|
| Auth/cookie error | Session expired | `notebooklm auth check` then `notebooklm login` |
| "No notebook context" | Context not set | Use `-n <id>` flag or `notebooklm use <id>` |
| "No result found for RPC ID" | Rate limiting | Wait 5-10 min, retry |
| `GENERATION_FAILED` | Google rate limit | Wait and retry later |
| Download fails | Generation incomplete | Check `artifact list` for status |
| RPC protocol error | Google changed APIs | May need CLI update: `pip install -U notebooklm-py` |

## Exit Codes

| Code | Meaning |
|------|---------|
| 0 | Success |
| 1 | Error (not found, failed) |
| 2 | Timeout (wait commands only) |

## Known Limitations

**Reliable:** Notebooks, sources, chat, mind-map, study-guide, report, data-table

**Unreliable (rate-limited):** Audio, video, quiz, flashcards, infographic, slide deck

**Processing times:**

| Operation | Typical | Timeout |
|-----------|---------|---------|
| Source processing | 30s–10 min | 600s |
| Research (fast) | 30s–2 min | 180s |
| Research (deep) | 15–30+ min | 1800s |
| Quiz/flashcards | 5–15 min | 900s |
| Audio | 10–20 min | 1200s |
| Video | 15–45 min | 2700s |

## Troubleshooting

```bash
notebooklm auth check          # diagnose auth issues
notebooklm auth check --test   # full auth validation with network test
notebooklm --version           # check version
notebooklm skill install       # update the upstream Claude Code skill
```
