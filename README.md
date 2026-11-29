# Tarik Script Writer

A script studio for the **Antigravity CLI** (`agy`). It writes long-form YouTube voice-overs in **Moroccan Darija** (essays, explainers, documentaries) and **gets better with every video**.

- **No setup forms, no commands to remember.**
- **Give it research.** It decides the best way to tell the story and writes the whole script.
- **React to it however you like.** It adapts, and it remembers what it learned.

The AI doesn't remember anything between sessions, so the learning lives in files:
- your style rules
- your Darija word choices
- a scoreboard of past videos

The AI reads those files before every script and updates them after every piece of feedback.

---

## Setup (once)
1. Install the [Antigravity CLI](https://antigravity.google/docs) and sign in.
2. Clone this repo:
   ```bash
   git clone https://github.com/matmat45/Tarik-script-writer.git
   ```
   If you've never used git on this computer, tell it your name once. The AI saves your work with git, and git needs a name to save.
   ```bash
   git config --global user.name "Your Name"
   ```
   ```bash
   git config --global user.email "you@example.com"
   ```
3. Open the CLI inside it:
   ```bash
   cd Tarik-script-writer && agy
   ```
4. Optional: install Python 3 for the helper tools (word counts, timeline, Darija lint, diff). The skills work without it; the AI then does those checks by reading the files.
5. Optional: stop the permission prompts. The skills run the helper tool, copy files and make local git commits. To let them do that without asking each time, add this to `~/.gemini/antigravity-cli/settings.json`. If the file already has other settings, keep them and add the `permissions` block next to them.
   ```json
   {
     "permissions": {
       "allow": [
         "command(python3 tools/script_tools.py)", "command(python tools/script_tools.py)",
         "command(mkdir)", "command(cp)", "command(ls)", "command(cat)",
         "command(git status)", "command(git diff)", "command(git log)",
         "command(git add)", "command(git commit)"
       ]
     }
   }
   ```
   Antigravity has no per-project permission file, so this goes in your user settings. It only allows local commits; pushing still asks.
   The same `python3 tools/script_tools.py` rule also lets the YouTube downloader (below) reach the internet. Antigravity's sandbox has no network, but a command with an allow rule may run outside it.
6. Optional: install [yt-dlp](https://github.com/yt-dlp/yt-dlp), so you can give it YouTube links to study. Use `pip install -U yt-dlp`, `brew install yt-dlp` or `winget install yt-dlp`.

That's it. `brain/channel.md` fills itself in as the AI learns your preferences. You can edit it whenever you like, and anything you write there counts as a firm rule.

## How a video goes

**1. Paste your research,** plus any notes: questions to answer, things to include or avoid.

Write in English, Darija or a mix, whatever lets you explain your idea best. The research can be in any language too (English, French, fusha, Darija, mixed). The script always comes out in Darija, and quotes from other languages are translated faithfully, with who said them.

> Here's my research on the water crisis in Morocco. Make sure it answers why we still export watermelons.

The AI then:
- picks the **story mode** that fits the material (investigation, narrative documentary, explainer, essay, rise and fall, or comparison)
- picks the angle, the hook, the length and the tone
- writes the full script into `videos/<date-slug>/script.md`
- reviews it as a bored viewer would, and fixes its weakest moments
- tells you what it decided and why

It also keeps two alternative hooks in `outline.md`, in case you want to swap.

**2. React any way you like:**
- edit `script.md` directly
- leave notes inside it in `[[double brackets]]`
- paste your edited version into the chat
- or just say what you think: *"too formal"*, *"chapter 2 drags"*, *"use hook B"*, *"I love the ending"*

It works out what you changed and why, rewrites the parts you haven't reviewed yet the same way, and shows a short **Learned** list.

Repeat this as often as you like. You don't have to edit the whole script: edit the first part, and it carries your changes through the rest.

**3. Say "final".** It freezes `final.md` and measures how much of its first draft you had to change: the **v1 edit rate**.

**4. Record and publish.** Afterwards, send whatever you have:
- the YouTube Studio numbers
- a screenshot of the retention graph
- or just *"it flopped"*

It matches the drops in the graph to the exact sentences that were playing and learns from them. About 7 days and 28 days after publishing are the most useful times to send numbers.

**Any time:** give it videos from other creators, in any language. It extracts their techniques as ideas to test, and keeps only the ones that work on *your* videos.
- **Easiest: YouTube links.** Paste one link, several, or a channel ("study the last 5 videos of this channel"). With yt-dlp installed, it downloads each video's captions, chapters, description and top comments.
  - It also measures **how the video performed** against that channel's usual views, so you don't have to look it up.
  - With several videos, it also compares them: what the strongest ones share.
- **Or paste/name a transcript:** anything with timestamps works best: YouTube's "Show transcript" text, `.srt`, `.vtt`, or JSON. It then measures the real timing: hook length in seconds, pace, re-hook spacing.
- **Plain text** works too.
- **Your notes are optional but valuable:** why you like it (the analysis focuses there), and how it performed if you're not giving a link (an outlier counts as stronger evidence). See `references/README.md`.
- **Darija creators** can also teach it natural Darija phrasing, which it saves as phrasing to try, not as your voice.

The slash commands (`/write-script`, `/adapt-edits`, `/log-results`, `/study-reference`, `/consolidate`, `/update-studio`) exist as shortcuts, but you never need them. If you start a new skill mid-session, run `/skills reload`.

## How it learns, without learning the wrong things
- **It applies lessons right away.** You never approve anything. Each round ends with a numbered **Learned** list; say **"undo 2"** to drop any item.
- **Everything is committed locally,** so any lesson can be rolled back later.
- **Lessons start weak.** A new rule starts as a `hypothesis`: it's used only where it fits, and it needs more evidence to rise to `tested` and then `proven`. One viral video can't rewrite your style.
- **Your own words are rules.** Say "always…" or "never…" and it becomes a `user-rule` immediately. Only you can change one of those.
- **It learns *when*, not just *what*.** Every lesson is tagged with the kind of video it came from (story style, tone, topic, part of the script). When video 2 contradicts something from video 1, it checks whether the videos were different first.
  - **Different kinds of video:** it keeps both lessons, each for its own kind.
  - **Same kind of video:** the old lesson gets weaker.
  - **Unclear:** it asks you one short question.
- **What you keep counts too.** When you say "final", every rule it applied that you left untouched gets a small vote of confidence.
- **Fact fixes stay one-offs.** Correcting a fact never becomes a style rule.
- **Evidence has a ranking:** your published results > your edits > other creators.
- **The script is judged on what it controls:** retention (the hook, where viewers drop, the ending). Click-through rate belongs to the title and thumbnail.
- **One experiment per video.** A technique is tried on purpose, and the results say whether it worked. Over time it also learns **which story modes work for which topics** on your channel.
- **The lexicon learns your Darija.** Every word you swap becomes a "say X, not Y" rule that the lint enforces from then on.
- **Two numbers track progress:** the v1 edit rate (going down) and APV / 0:30 retention (going up). Both are in `brain/scoreboard.md`.
- **Every ~5 videos** it suggests `/consolidate`, which cleans up the rules and shows you what it has learned so far.

### Prefer more control?
In `brain/channel.md` → *Workflow preferences* you can:
- **turn on the outline checkpoint**, to approve the angle and chapters before it drafts
- **turn off auto-learn**, so every lesson is proposed first
- **turn off auto-commit**

## Updating: your work is never touched
When the studio gets improvements, say **"update yourself"** in the chat. The AI:
1. saves any unsaved work
2. makes a backup point
3. pulls the new version and merges it properly (no overwriting)
4. adapts your memory files if the new version needs it
5. tells you what's new

If something feels off afterwards, say **"undo the update"**.

**Why it's safe:** the files are split into two kinds.
- **The engine:** skills, tools, `AGENTS.md`, README, `brain/style-guide.md`. Updates replace these.
- **Your files:** the rest of `brain/`, plus `videos/` and `references/`. Updates never touch these.
  - When a new version needs your memory in a new shape, it ships an **upgrade note** (`upgrades/`). Your AI applies it to your files and keeps everything learned.

So an update can't collide with your work. If it ever did, it stops, changes nothing, and tells you.

**Two habits:**
- **Don't edit engine files yourself.** Put your preferences in `brain/channel.md`, which overrides the engine, or ask for the change to be made in the studio itself.
- **Back up:** say **"back up my work"** and it pushes to GitHub.
  - If your GitHub repo is public, your scripts and memory will be public too.
  - To keep them private: the repo's Settings → General → Danger Zone → Change visibility.

## What's where
```
AGENTS.md              always-on rules for the AI (kept short on purpose)       [engine]
MAINTAINING.md         rules for whoever improves the studio                    [engine]
.agents/skills/        the six skills                                           [engine]
tools/script_tools.py  stats · timeline · lint · diff · transcript · fetch · update   [engine]
upgrades/              notes that adapt your memory to a new version            [engine]
brain/
  style-guide.md       the base retention framework and the story modes         [engine]
  house-style.md       your proven rules, graduated from the playbook           [yours]
  channel.md           audience, persona, pace, preferences (fills in as it learns)  [yours]
  playbook.md          learned rules with evidence and status                   [yours]
  lexicon.md           Darija word choices, spelling conventions, words to avoid  [yours]
  swipe-file.md        your best hooks, re-hooks and lines, with performance    [yours]
  scoreboard.md        every video's numbers, story mode and edit rate          [yours]
  upgrades-applied.md  which upgrade notes your memory has received             [yours]
videos/<date-slug>/    one folder per video (see videos/README.md)              [yours]
references/            other creators' videos, transcripts and analyses         [yours]
```

## Helper tools
The AI runs these itself. You can too:
```bash
python3 tools/script_tools.py stats videos/<folder>/script.md
```
```bash
python3 tools/script_tools.py lint videos/<folder>/script.md
```
```bash
python3 tools/script_tools.py timeline videos/<folder>/final.md --duration 14:32 --at 0:45,3:10,7:22
```
```bash
python3 tools/script_tools.py diff videos/<folder>/versions/v1-ai.md videos/<folder>/script.md
```
```bash
python3 tools/script_tools.py transcript references/<folder>/transcript.md
```
```bash
python3 tools/script_tools.py fetch https://www.youtube.com/watch?v=… https://youtu.be/…
```
Downloads YouTube references (needs yt-dlp). For a channel or playlist, add `--limit 5`. If YouTube asks for a sign-in check, add `--cookies-from-browser chrome`.
For a timestamped reference transcript: real pace, the exact first 30 and 60 seconds, and pace per minute.

On Windows, use `python` instead of `python3`.

## Tips
- **Say *why* when you can.** "Too formal" teaches more than a silent edit.
- **Edit the hook and the first chapter carefully.** Those patterns get carried through everything after them.
- **Give it more research than you think it needs.** Small, specific facts make the best hooks, and more material means a better story-mode choice.
