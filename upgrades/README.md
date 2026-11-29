# Upgrade notes

Your memory files (`brain/` except `style-guide.md`, plus `videos/` and `references/`) belong to you. Studio updates never edit them directly, so updating can never collide with what the AI has learned.

When an improvement needs your memory in a new shape (a new table, a new section, a renamed field), the update ships a numbered **upgrade note** here instead. After an update, your local AI applies each new note to *your* files, keeps everything already learned, and records it in `brain/upgrades-applied.md`.

## Format: `NNNN-short-name.md`
```
# NNNN: Title

**Why:** one or two sentences.

**Files:** brain/lexicon.md (and any others)

**Steps** (each one safe to repeat: check first, change only if it's not already done):
1. In `brain/lexicon.md`, table "Fusha → Darija": add these rows if they're missing: …
2. …

**Check:** how to confirm it worked, e.g. "lint still parses the lexicon".
```

Rules for writing a note:
- Never delete or rewrite learned content. Add, rename or move, and keep every learned row, rule and evidence line.
- Each step must be safe to run twice.
- Number notes in order. Never edit a note after it's released; fix it with a new note.
