# Maintaining the studio

For whoever changes the studio itself (a person, or an AI working on the GitHub repo). Follow these rules so every update reaches the user without touching their work.

## Who owns what
| Engine: updates may change these | The user's: updates never touch these |
|---|---|
| `.agents/` (skills, templates) | `brain/channel.md`, `brain/playbook.md`, `brain/lexicon.md` |
| `tools/` | `brain/swipe-file.md`, `brain/scoreboard.md`, `brain/house-style.md` |
| `upgrades/` | `brain/upgrades-applied.md` |
| `AGENTS.md`, `README.md`, `MAINTAINING.md`, `.gitignore` | `videos/*` (except `videos/README.md`) |
| `brain/style-guide.md` (the base craft) | `references/*` (except `references/README.md`) |
| `videos/README.md`, `references/README.md` | |

The same list lives in `ENGINE_PATHS` in `tools/script_tools.py`; keep the two in sync.

## Rules
1. **Never edit a user-owned file in an update,** not even to fix a typo or add a seed row. The user's copy has diverged, and any edit can conflict.
2. **Ship format changes as an upgrade note** in `upgrades/NNNN-name.md` (see `upgrades/README.md`). The user's local AI applies it to their real files.
3. **New user-owned files:** create them through an upgrade note too ("create `brain/x.md` with this content if it doesn't exist"). If an update adds them directly, an install that already made one would conflict.
4. **Engine files must work with old brains.** If a skill needs a new field, it should cope when the field is missing, or an upgrade note must add it.
5. **Test before releasing:** run `python3 tools/script_tools.py update` in a copy that has local commits to user files. It must merge cleanly.
