---
name: wrapup
description: Session wrap-up for "Sahib's AI Brain" - summarize the current session and append it as a source to a persistent NotebookLM notebook. Creates the notebook on first run and remembers its ID.
version: 1.0.0
author: community
license: MIT
prerequisites:
  commands: [notebooklm]
  python: ">=3.10"
metadata:
  hermes:
    tags: [Session, NotebookLM, Memory, Knowledge-Base, Wrapup, Productivity]
    related_skills: [notebooklm]
---

# Wrapup — Session Summary → Sahib's AI Brain

At the end of each session, `/wrapup` (or "wrap up this session") synthesizes what was discussed
and appends it as a dated text source to a persistent NotebookLM notebook called
**"Sahib's AI Brain"**.

## Activation

- User says `/wrapup`
- User says "wrap up", "end session", "save this session", "update my brain"

## Workflow

### Step 1 — Find or Create the Brain Notebook

```bash
BRAIN_ID_FILE="${NOTEBOOKLM_HOME:-$HOME/.notebooklm}/brain_id"

if [ -f "$BRAIN_ID_FILE" ]; then
    BRAIN_ID=$(cat "$BRAIN_ID_FILE")
    echo "Brain notebook: $BRAIN_ID"
else
    echo "No brain notebook found — will create on confirmation."
fi
```

If `brain_id` does not exist, **ask the user**:
> I don't have a brain notebook ID saved. Would you like me to create "Sahib's AI Brain"
> in NotebookLM and remember it for future sessions?

On confirmation:
```bash
BRAIN_ID=$(notebooklm create "Sahib's AI Brain" --json | python3 -c "import sys,json; print(json.load(sys.stdin)['id'])")
mkdir -p "${NOTEBOOKLM_HOME:-$HOME/.notebooklm}"
echo "$BRAIN_ID" > "${NOTEBOOKLM_HOME:-$HOME/.notebooklm}/brain_id"
echo "Created and saved brain ID: $BRAIN_ID"
```

### Step 2 — Write the Session Summary

Compose a structured summary of the current conversation. Include:

- **Date:** today's date (ISO format)
- **Session title:** a short descriptive title derived from the main topics
- **Key topics:** bullet list of what was discussed
- **Decisions / outputs:** any decisions made, code written, plans created
- **Open threads:** unresolved questions or next steps
- **Notable URLs / files:** resources referenced

Write the summary to a temp file:
```bash
SUMMARY_FILE=$(mktemp /tmp/session-YYYYMMDD-XXXXXX.md)
cat > "$SUMMARY_FILE" << 'ENDSUMMARY'
# Session: <title>
**Date:** <ISO date>

## Topics Covered
- <topic 1>
- <topic 2>

## Key Outputs
- <output 1>
- <output 2>

## Open Threads
- <thread 1>

## Resources
- <url or file>
ENDSUMMARY
```

### Step 3 — Add Summary to Brain Notebook

```bash
notebooklm source add "$SUMMARY_FILE" --notebook "$BRAIN_ID"
rm "$SUMMARY_FILE"
```

If the source add fails, surface the error and offer to retry.

### Step 4 — Confirm

Report to the user:
> Session saved to "Sahib's AI Brain" (notebook ID: `$BRAIN_ID`).
> Source: "Session: <title> — <date>"

## First-Run Checklist

1. `notebooklm status` — confirm auth is working
2. Check for `~/.notebooklm/brain_id` — create notebook if absent
3. Compose and save session summary
4. Add summary as source to the brain notebook

## Managing the Brain ID

The brain notebook ID is stored in:
```
${NOTEBOOKLM_HOME:-~/.notebooklm}/brain_id
```

To reset and start fresh (e.g. if the notebook was deleted):
```bash
rm ~/.notebooklm/brain_id
```
The next `/wrapup` will offer to create a new "Sahib's AI Brain".

To point to an existing notebook instead of creating a new one:
```bash
echo "<your-notebook-id>" > ~/.notebooklm/brain_id
```

## Asking Questions About Past Sessions

After several wrapups, the brain notebook accumulates session summaries. Use them with:

```bash
notebooklm use $(cat ~/.notebooklm/brain_id)
notebooklm ask "What did I decide about X last week?"
notebooklm ask "Summarize my recent sessions"
notebooklm ask "What are my open threads?"
```

## Error Handling

| Error | Action |
|-------|--------|
| Auth error | Run `notebooklm login`, then retry wrapup |
| Notebook not found | Delete `~/.notebooklm/brain_id`, re-run wrapup to recreate |
| Source add fails | Retry once; if still failing, save summary locally as `~/wrapup-<date>.md` |
| `notebooklm` not found | `pip install notebooklm-py` |
