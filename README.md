# Tarik Script Writer

A script studio for the **Antigravity CLI** (`agy`). It writes long-form YouTube voice-overs in **Moroccan Darija** (essays, explainers, documentaries) and **gets better with every video**.

The AI doesn't remember anything between sessions, so the learning lives in files:
- your style rules
- your Darija word choices
- a scoreboard of past videos

The skills read these before every script and update them, with your approval, after every edit and every result.

---

## Setup (once)
1. Install the [Antigravity CLI](https://antigravity.google/docs) and sign in.
2. Clone this repo and open the CLI inside it:
   ```bash
   git clone https://github.com/matmat45/Tarik-script-writer.git
   ```
   ```bash
   cd Tarik-script-writer && agy
   ```
3. Type `/skills` and check that the five skills are listed. If a session was already open, run `/skills reload` first.
4. **Fill in `brain/channel.md`** (10 minutes): niche, audience, persona, who records the voice, target length. This one file improves every script more than anything else.
5. Optional but recommended: Python 3 for the helper tools (word counts, timeline, Darija lint, diff). Without it the skills still work; the AI just does those checks by reading the files.

## The loop, for every video

1. **`/write-script`**: paste or point to your research, and add your notes: the angle, the questions the video must answer, things to include or avoid, the target length.
   - It first shows you 3 hook options and a chapter outline. Pick one or adjust it.
   - It then writes `videos/<date-slug>/script.md`, checks it against your rules, and fixes its own weak spots.
2. **Edit `script.md` yourself.** Change words, cut, rewrite. Leave notes anywhere in `[[double brackets]]`, e.g. `[[make this funnier]]`.
   - You don't have to edit everything. Edit the first part, then run…
3. **`/adapt-edits`**: it compares your version with its draft and works out *what* you changed and *why*.
   - It asks only about what it can't tell, then rewrites the parts you haven't reviewed yet in the same way.
   - It proposes new rules and word swaps; you approve with "ok" or "ok except 2".
   - Repeat steps 2–3 as many times as you like.
4. **Say "final"** (or `/adapt-edits final`). It freezes `final.md` and measures how much of the first draft you had to change: the **v1 edit rate**.
5. **Record and publish.**
6. **`/log-results`** after ~7 days, and again at 28 days. Paste the YouTube Studio numbers or share a screenshot:
   - APV and average view duration
   - retention at 0:30
   - the timestamps where the graph drops or spikes
   It maps each drop to the exact sentence that was playing and updates the rules with evidence.
7. **`/consolidate`** every ~5 videos. It cleans up the rules and shows you what the system has learned, with trends.

Other creators' scripts can go in any time:
- **`/study-reference`** with a transcript (YouTube → description → "Show transcript").
- It extracts their techniques as ideas **to test**. They become rules only if they work on *your* videos.

## How it learns (and why it doesn't learn the wrong things)
- **Evidence-based rules.** Every rule in `brain/playbook.md` records where it came from and has a status: `hypothesis` → `tested` → `proven` (or `retired`).
  - One viral video doesn't rewrite your style.
  - A rule earns its place over several videos.
- **Evidence has a ranking:** your published results > your edits > other creators.
- **You approve every change to the brain.** A fact correction never becomes a style rule.
- **The script is judged on what it controls:** retention, meaning the hook, where viewers drop, the ending. Click-through rate belongs to the title and thumbnail.
- **One experiment per video.** A technique is tried on purpose, then `/log-results` says whether it worked. That is how the scripts keep improving instead of repeating the same formula.
- **The lexicon learns your Darija.** Every word you swap becomes a "say X, not Y" rule, and the lint flags it in future drafts. This is usually where the editing time drops first.
- **Two numbers track progress:** the v1 edit rate (going down) and APV / 0:30 retention (going up). Both live in `brain/scoreboard.md`.

## Starting with no past scripts
That's fine:
- The first ~3 videos build your baseline.
- The edit loop starts learning from the very first draft.

To speed it up, run `/study-reference` on 2–3 videos you admire, in Darija or any other language, before your first script.

## What's where
```
AGENTS.md              always-on rules for the AI (kept short on purpose)
.agents/skills/        the five skills (each one is a slash command)
brain/
  channel.md           who you are, audience, persona, pace, targets  ← fill this in
  style-guide.md       the base retention framework
  playbook.md          learned rules with evidence and status
  lexicon.md           Darija word choices, spelling conventions, words to avoid
  swipe-file.md        your best hooks, re-hooks and lines, with performance
  scoreboard.md        every video's numbers and edit rate
videos/<date-slug>/    one folder per video (see videos/README.md)
references/            other creators' transcripts and analyses
tools/script_tools.py  stats · timeline · lint · diff
```

## Helper tools
```bash
python3 tools/script_tools.py stats videos/<folder>/script.md
```
Word count, estimated duration, chapters, long sentences, stretches with no re-hook.
```bash
python3 tools/script_tools.py lint videos/<folder>/script.md
```
Fusha and other-dialect words from the lexicon, Latin-script words, a greeting before the hook, early end-signals.
```bash
python3 tools/script_tools.py timeline videos/<folder>/final.md --duration 14:32 --at 0:45,3:10,7:22
```
What was being said at each timestamp.
```bash
python3 tools/script_tools.py diff videos/<folder>/versions/v1-ai.md videos/<folder>/script.md
```
What changed, the edit rate, and the `[[notes]]`.

On Windows, use `python` instead of `python3`.

## Tips
- **Commit after each session** (the AI offers). Git history becomes the story of how your style evolved, and a bad rule can be rolled back.
- **Tell it *why* when you can.** "Too formal" teaches more than a silent edit.
- **Edit the hook and the first chapter carefully** before running `/adapt-edits`. Those patterns get applied to everything after them.
- **Give it more research than you think it needs.** Small, specific facts make the best hooks.
