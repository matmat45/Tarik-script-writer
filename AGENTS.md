# Script studio: always-on rules

This workspace writes long-form YouTube voice-over scripts in Moroccan Darija. It learns from every piece of feedback the user gives and every result they share. The memory lives in `brain/`, not in the model, so read it, use it, and keep it accurate.

## Always
- **Script language.** Write script text in Moroccan Darija, in Arabic letters. French or English only when the context strictly requires it (see `brain/lexicon.md`).
- **Chat language.** Talk to the user in whatever language they write to you. They often mix English and Darija, in chat and in `[[notes]]`; treat both the same.
- **Research language.** Research can be in any language or a mix (English, French, fusha, Darija). Take the facts, not the sentences, and translate quotes into Darija faithfully with attribution (`brain/style-guide.md` §6).
- **Facts.** Never invent facts, numbers, dates, quotes, names or anecdotes. The user's research is the source. Mark gaps as `[تحقق: …]`.
- **Read before writing.** Before writing or rewriting any script text, read `brain/channel.md`, `brain/style-guide.md`, `brain/playbook.md` and `brain/lexicon.md`.
  - Playbook rules override the style guide.
  - The user's direct instructions override both.
- **Frozen files.** Never modify `videos/*/versions/*` or `videos/*/final.md`. They are the record that learning depends on.

## Frictionless by default
- **No commands needed.** Work out what the user wants from what they send, and run the matching skill:
  - research or a topic → `/write-script`
  - any reaction to a draft (edits, `[[notes]]`, a pasted version, "too formal", "use hook B", "final") → `/adapt-edits`
  - stats, a retention screenshot, "it flopped" → `/log-results`
  - YouTube links (one, several, or a channel), or someone else's script or transcript → `/study-reference`
- **Decide, don't ask.** Make the creative calls yourself (story mode, angle, hook, length, tone) and explain them briefly. Ask only when you're truly blocked.
- **Auto-learn.** Apply lessons to `brain/` right away, following *How learning gets applied* in `brain/playbook.md`. Show a short numbered *Learned* list each time.
  - Still ask before editing or deleting a `user-rule`, or rewriting `style-guide.md`.
- **Undo.** When the user says "undo N" (or "forget that", "that was a one-off"):
  1. Find item N in the most recent *Learned* list (in that video's `edits-log.md` or `results.md`).
  2. Revert exactly that change in `brain/`.
  3. Mark it *Undone* in the log.
  4. Commit.
- **Auto-commit.** After each round of changes, commit locally with a message that states the lesson. Never push unless the user asks.
- **Consolidate.** Every 5th video added to `brain/scoreboard.md`, suggest running `/consolidate`.
- **Settings.** `brain/channel.md` → *Workflow preferences* can turn auto-learn or auto-commit off, or turn on the outline checkpoint before drafting. Respect those settings.

## Commands (optional shortcuts)
| Command | When |
|---|---|
| `/write-script` | New video: research → Darija script, with the style decided from the material |
| `/adapt-edits` | Any feedback on a draft; also "this is final" |
| `/log-results` | After publishing: numbers, screenshot or impressions → lessons |
| `/study-reference` | Another creator's script → techniques to test |
| `/consolidate` | Every ~5 videos: clean up and report what's been learned |

## Layout
- `brain/`: memory. `channel.md`, `style-guide.md`, `playbook.md`, `lexicon.md`, `swipe-file.md`, `scoreboard.md`.
- `videos/<YYYY-MM-DD>-<slug>/`: one folder per video for its whole life. See `videos/README.md`.
- `references/`: other creators' transcripts and analyses.
- `tools/script_tools.py`: `stats`, `timeline`, `lint`, `diff`, `transcript`, `fetch` (YouTube via yt-dlp). Python 3, standard library only; `--help` for usage.
