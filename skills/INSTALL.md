# NotebookLM + Wrapup Skills — Install & Handoff

Two skills added to this repo:

```
skills/
├── note-taking/
│   └── notebooklm/
│       ├── SKILL.md            ← Claude Code variant (interactive Playwright login)
│       └── SKILL-Cowork.md     ← Co-work variant (env-var auth, needs cookie paste)
└── productivity/
    └── wrapup/
        └── SKILL.md            ← Customized for "Sahib's AI Brain"
```

## Why two notebooklm variants?

The bundle assumes two environments:

- **Claude Code** (CLI on your machine): Can run a Playwright browser to log into Google
  interactively. Use `skills/note-taking/notebooklm/SKILL.md`.
- **Co-work** (sandboxed app): Cannot open a browser. Needs a stripped Google session cookie JSON
  pasted into an env var. Use `skills/note-taking/notebooklm/SKILL-Cowork.md`.

## CRITICAL — Auth handoff for the Co-work variant

`SKILL-Cowork.md` has a placeholder `<PASTE_STRIPPED_AUTH_JSON_HERE>`. Until replaced, every
notebooklm call will fail with an auth error.

**To fill it in (one-time, repeat when cookies expire):**

On your local Claude Code session (where you already ran `notebooklm login`), run:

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

Copy the single-line JSON output, open `skills/note-taking/notebooklm/SKILL-Cowork.md`, and
replace all occurrences of `<PASTE_STRIPPED_AUTH_JSON_HERE>` with it.

Cookies typically last a few weeks. When you see auth errors, regenerate.

## Order of operations on first run

1. Fill in the Co-work skill auth (above).
2. Trigger the notebooklm skill — say "create a NotebookLM notebook called test" — to confirm
   the cookie works.
3. Trigger the wrapup skill — say "/wrapup" — at the end of a session. On first run it will
   offer to create "Sahib's AI Brain" and save the notebook ID to `~/.notebooklm/brain_id`.

## Caveats

- **Sandboxed bash is per-call**: each bash call in Co-work starts fresh — no PATH or env
  carryover. The Co-work variant handles this by re-exporting `NOTEBOOKLM_AUTH_JSON` and
  re-running `pip install` in the same call as each notebooklm command. "command not found"
  or auth errors are almost always caused by a missing preamble.
- **Cookie storage is plaintext**: the stripped JSON in `SKILL-Cowork.md` is a Google session
  token. Treat it like a credential — don't commit it to a public repo or share the file.
- **Rate limits**: NotebookLM artifact generation (audio, video, quiz) hits Google rate limits
  regularly. Expect some retries.
- **Unofficial API**: `notebooklm-py` is reverse-engineered. Google can break it without notice.
- **Python 3.10+ required** for `notebooklm-py`.
