---
name: notebooklm
description: Complete API for Google NotebookLM - full programmatic access including features not in the web UI. Cowork variant: uses NOTEBOOKLM_AUTH_JSON env var (no browser login). Requires cookie JSON pasted into the skill file before use.
version: 1.0.0
author: community
license: MIT
metadata:
  hermes:
    tags: [NotebookLM, Google, AI, Notes, Research, Podcast, Audio, Automation, Cowork]
    related_skills: [wrapup, obsidian]
    variant: cowork
---

# NotebookLM Automation (Co-work Variant)

Same capabilities as the Claude Code variant, but authenticated via an env var instead of a
browser session. Required for sandboxed Co-work environments where `notebooklm login`
(Playwright browser) cannot run.

## Auth Setup (One-Time)

**On your local Claude Code session** (where you already ran `notebooklm login`), run:

```bash
python3 << 'PYEOF'
import json, os
with open(f"{os.path.expanduser('~')}/.notebooklm/storage_state.json") as f:
    data = json.load(f)
essential = {".google.com", "notebooklm.google.com", "accounts.google.com"}
skip = {"_gcl_au", "_ga", "_ga_W0LDH41ZCB", "OTZ", "ACCOUNT_CHOOSER"}
stripped = {
    "cookies": [c for c in data["cookies"] if c["domain"] in essential and c["name"] not in skip],
    "origins": [o for o in data.get("origins", []) if "notebooklm" in o.get("origin", "")]
}
print(json.dumps(stripped, separators=(',',':')))
PYEOF
```

Copy the single-line JSON output and replace `<PASTE_STRIPPED_AUTH_JSON_HERE>` below with it.

**Cookies typically last a few weeks.** When you see auth errors, regenerate.

> ⚠️ This file contains a Google session token. Do not commit it to a public repo.

## Inline Auth JSON

```
NOTEBOOKLM_AUTH_JSON=<PASTE_STRIPPED_AUTH_JSON_HERE>
```

## Installation (per-call pattern)

Because Co-work bash is sandboxed per call (no PATH or env carryover), every bash block
that calls `notebooklm` must re-export the auth JSON and pip-install in the same call:

```bash
export NOTEBOOKLM_AUTH_JSON='<PASTE_STRIPPED_AUTH_JSON_HERE>'
pip install -q notebooklm-py
notebooklm list
```

Replace the placeholder in both places above with your stripped JSON.

## When This Skill Activates

Same intent detection as the standard variant:
- "Create a podcast about [topic]"
- "Summarize these URLs/documents"
- "Generate a quiz from my research"
- "/notebooklm", "use notebooklm"

## Autonomy Rules

Same as standard variant (see SKILL.md). In Co-work, substitute the per-call auth preamble
for any shell snippet that calls `notebooklm`:

```bash
# Preamble required at start of EVERY bash call that uses notebooklm
export NOTEBOOKLM_AUTH_JSON='<PASTE_STRIPPED_AUTH_JSON_HERE>'
pip install -q notebooklm-py

# Then your command:
notebooklm list
notebooklm create "My Notebook"
notebooklm source add "https://example.com"
```

## Quick Reference

| Task | Command (after preamble) |
|------|---------|
| Verify auth | `notebooklm auth check` |
| List notebooks | `notebooklm list` |
| Create notebook | `notebooklm create "Title"` |
| Set context | `notebooklm use <notebook_id>` |
| Show context | `notebooklm status` |
| Add URL source | `notebooklm source add "https://..."` |
| Add file | `notebooklm source add ./file.pdf` |
| List sources | `notebooklm source list` |
| Chat | `notebooklm ask "question"` |
| Generate podcast | `notebooklm generate audio "instructions"` |
| Check artifact | `notebooklm artifact list` |
| Download audio | `notebooklm download audio ./output.mp3` |
| Download report | `notebooklm download report ./report.md` |

See `SKILL.md` for the full command reference, generation types, workflows, and error handling.

## Full Example Workflow

```bash
export NOTEBOOKLM_AUTH_JSON='<PASTE_STRIPPED_AUTH_JSON_HERE>'
pip install -q notebooklm-py

# Create and populate a notebook
notebooklm create "Research: My Topic" --json
# → {"id": "abc123...", "title": "Research: My Topic"}

notebooklm use abc123
notebooklm source add "https://example.com/article"
notebooklm source list --json         # wait until status=ready

notebooklm ask "What are the key points?"
```

For long-running generation (audio, video, quiz), use the subagent pattern described in
`SKILL.md` — the same preamble applies inside the subagent's bash calls.

## Troubleshooting

**"Auth error" or "Session Expired"** → Cookies have expired. Re-run the extraction script
above (on Claude Code), paste the new JSON, and update both placeholder occurrences in this file.

**"command not found: notebooklm"** → `pip install -q notebooklm-py` was not included in the
same bash call. Each Co-work bash call starts from a clean environment.

**"NOTEBOOKLM_AUTH_JSON not set"** → `export NOTEBOOKLM_AUTH_JSON='...'` was not included in
the same bash call, or the placeholder was not replaced.

**Rate limit errors on generation** → Wait 5-10 min and retry. See `SKILL.md` for the full
error handling table.
