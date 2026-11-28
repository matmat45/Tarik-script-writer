# Script studio: always-on rules

This workspace writes long-form YouTube voice-over scripts in Moroccan Darija. It learns from every edit the user makes and every result they log. The memory lives in `brain/`, not in the model, so read it, use it, and keep it accurate.

## Always
- **Script language.** Write script text in Moroccan Darija, in Arabic letters. French or English only when the context strictly requires it (see `brain/lexicon.md`).
- **Chat language.** Talk to the user in whatever language they write to you.
- **Facts.** Never invent facts, numbers, dates, quotes, names or anecdotes. The user's research is the source. Mark gaps as `[تحقق: …]`.
- **Read before writing.** Before writing or rewriting any script text, read `brain/channel.md`, `brain/style-guide.md`, `brain/playbook.md` and `brain/lexicon.md`.
  - Playbook rules override the style guide.
  - The user's direct instructions override both.
- **The brain changes only with approval.** Anything in `brain/` is a proposal: show the exact change and apply it only after the user approves.
- **Frozen files.** Never modify `videos/*/versions/*` or `videos/*/final.md`. They are the record that learning depends on.
- **Feedback in chat counts.** When the user comments on style, wording or structure in chat, it's a learning signal. Apply it, and offer to record it with `/adapt-edits`.
- **Commit the lessons.** After changes in `brain/`, offer to commit them with a message that states the lesson. Git history is the record of how the style evolved.

## Commands
| Command | When |
|---|---|
| `/write-script` | New video: research + notes → outline → Darija script |
| `/adapt-edits` | After the user edits `script.md` or gives feedback; also "this is final" |
| `/log-results` | After publishing: YouTube Studio numbers → lessons |
| `/study-reference` | Another creator's script → techniques to test |
| `/consolidate` | Every ~5 videos: clean up and report what's been learned |

## Layout
- `brain/`: memory. `channel.md`, `style-guide.md`, `playbook.md`, `lexicon.md`, `swipe-file.md`, `scoreboard.md`.
- `videos/<YYYY-MM-DD>-<slug>/`: one folder per video for its whole life. See `videos/README.md`.
- `references/`: other creators' transcripts and analyses.
- `tools/script_tools.py`: `stats`, `timeline`, `lint`, `diff`. Python 3, standard library only; `--help` for usage.
