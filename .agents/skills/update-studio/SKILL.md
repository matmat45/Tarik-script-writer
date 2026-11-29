---
name: update-studio
description: Updates the script studio to the latest version from GitHub without touching the user's memory, videos or references. It saves unsaved work first, makes a backup point, merges safely, applies any upgrade notes to the brain, and reports what's new. It can also undo the last update and back the user's work up to GitHub. Use when the user says "update", "update yourself", "get the latest version", "is there an update?", "undo the update", "back up my work", "push my work", "حدّث راسك", "كاين شي تحديث؟".
---

# Update the studio

Updates replace only the engine: skills, tools, and the base style guide. The user's memory (`brain/` except `style-guide.md`), `videos/` and `references/` are theirs; updates never touch them (see `MAINTAINING.md`). Keep the whole thing to a single short exchange with the user.

## Update
1. **Save unsaved work.** If `git status --porcelain` shows changes, commit them: `git add -A && git commit -m "save: before update"`.
2. **Update.** Run `python3 tools/script_tools.py update`. It refuses to run over unsaved work, makes a backup point, merges, and lists any upgrade notes to apply.
   - **"Already up to date":** say so. Still do step 3 if it lists pending notes.
   - **"Update stopped … nothing was changed":** relay that it's safe and nothing changed, and which files collided. Don't try to resolve the collision by hand or edit engine files. Suggest reporting it to whoever maintains the studio.
   - **Can't reach GitHub, or git needs a name and email:** relay the message it printed, including the commands it shows.
3. **Apply pending upgrade notes,** in order. For each `upgrades/NNNN-*.md` it lists:
   1. Read the note and follow its steps exactly, on the files it names.
   2. Keep every learned row, rule and evidence line. Notes never delete what was learned.
   3. Run its check (for example, run `lint` if the lexicon changed).
   4. Add a line to `brain/upgrades-applied.md`: `- NNNN · <title> · applied <YYYY-MM-DD>`, replacing the "none yet" line if it's there.
   5. Commit: `git add -A && git commit -m "upgrade: NNNN <title>"`.
4. **Report**, in plain language:
   - what's new, from the commit list the update printed: features and fixes, not file names
   - what each upgrade note changed in their memory, if any
   - if skills changed: "Run `/skills reload`, or start a new conversation, so the new versions load."
   - "If anything feels off, say 'undo the update'."
5. **Offer a backup:** "Want me to back up your work to GitHub?"

## Undo the update
Run `python3 tools/script_tools.py update --undo`.
- It also reverts the upgrade notes that update applied: their `upgrade: …` commits belong to the update. So upgrade notes must always be committed with a message starting `upgrade: `.
- It refuses if other work was saved after the update (a script edit, a lesson), because undoing would lose that work. Relay its message: the pre-update backup point still exists, and the user can decide.
- Afterwards, remind them to run `/skills reload`.

## Back up to GitHub
1. Run `git push`. It asks the user for permission, as it should.
2. If GitHub rejects the push because it has newer commits, run the update first (above), then push again.
3. The first time, mention once: if the GitHub repo is public, the pushed scripts, research and memory are visible to anyone. They can make it private in the repo's Settings → General → Danger Zone → Change visibility.
