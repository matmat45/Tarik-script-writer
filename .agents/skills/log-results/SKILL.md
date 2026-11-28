---
name: log-results
description: Analyzes a published video's YouTube Studio results (retention graph, average percentage viewed, drop-off points, comments) against the exact script that was recorded, works out which writing choices helped or hurt, and updates the channel's rules with evidence. Use when the user shares video stats, analytics, retention or performance, says a video succeeded or failed, or says "results", "analytics", "النتائج", "الفيديو نجح", "الفيديو ما نجحش".
---

# Learn from results

Connect what happened in the retention graph to what was in the script, and be honest about it.
Performance has many causes: topic, title, thumbnail, editing, upload timing. Credit or blame the script only for what the script controls.

**Tools:** `python3 tools/script_tools.py <command>` (use `python` on Windows).

## Step 1: Find the video and its final script
- **Folder:** the one the user names. Otherwise the most recent one whose `brief.md` says `status: final` or `published`.
- **Script:** `final.md`. If it's missing, ask which file was recorded and copy that file to `final.md`.
- **Context:** read `brief.md` (hook type, experiment, rules applied) and `outline.md` (chapters, loops).

## Step 2: Collect the numbers
Copy `.agents/skills/log-results/resources/results-template.md` to `results.md`. If it already exists, update it: results can come in at 48 hours, 7 days and 28 days.
If the user shares a screenshot of the retention graph and you can read images, take the numbers from it.

**Required.** Ask once for whatever is missing:
- video length (mm:ss), and when the narration starts if the video opens without voice
- average percentage viewed (APV) and average view duration (AVD)
- retention at 0:30
- the biggest drops (timestamp and how steep) and any bumps or spikes (rewatches)

**Optional:**
- views and impressions at 7d and 28d
- CTR
- likes and comments (themes, or pasted)
- subscribers gained
- the comparison to the channel's typical video that YouTube shows

**CTR and impressions** reflect the title, thumbnail and topic. Record them, but don't judge the script on them.

## Step 3: Map the graph onto the script
Run `python3 tools/script_tools.py timeline videos/<folder>/final.md --duration <video length> --start <narration start> --at <t1>,<t2>,...`, listing every drop and spike timestamp. For each moment it shows the sentence playing, the one just before, and the one after.

For each drop or spike, record:
1. **What the script was doing there.** For example:
   - closing a loop without opening a new one
   - long background or context
   - a list of numbers
   - an early end-signal
   - a strong reveal
   - a joke
2. **Other likely causes:** dead time in the visuals, audio, an off-topic tangent in the edit.
3. **Your attribution confidence:** high, medium or low.

## Step 4: Diagnose
- **Hook:**
  - How does retention at 0:30 compare with the channel average (from `brain/scoreboard.md`)?
  - Which hook type was used?
  - Did the first ~15 seconds confirm the title's promise?
- **Body:** where do viewers leave, relative to the chapter transitions and re-hooks?
- **Ending:** how is retention in the last 10%? Did an end-signal come too early?
- **Experiment:** did it work, not work, or come out inconclusive? Why?
- **Rules applied:** for each rule ID in `brief.md`, is there evidence for or against? Only count it when the relevant moment is visible in the data.
- **Comments:** confusion, praise or corrections, each tied to a specific part of the script.

**Baseline:**
- With **fewer than 3 analyzed videos** there is no channel baseline yet. Say so, record everything, and draw only cautious, low-confidence lessons.
- **Never invent "industry benchmarks".**

## Step 5: Verdict and lessons
Write these in `results.md`:
- **Verdict:**
  - with ≥ 3 analyzed videos: winner, average or underperformer, relative to the channel average
  - before that: "baseline"
- **The 3 biggest lessons.**
- **What to do differently next time.**

## Step 6: Propose updates (the user approves)
Put everything in one numbered list:
1. **Playbook:** for each rule used, an evidence line with the moment and the number. Then promotions and demotions per the thresholds in `brain/playbook.md`, and new `hypothesis` rules from clear patterns.
2. **Swipe file:** hooks, re-hooks and lines that held or spiked retention, with the number.
3. **Scoreboard:** complete the row (length, APV, 0:30, AVD, views, verdict, key lesson). Once there are ≥ 3 analyzed videos, update the channel averages.
4. **Speaking pace:** words in `final.md` (from `stats`) ÷ narration minutes. Update the speaking pace in `brain/channel.md`, averaging it with the previous value if there is one.

Apply only the approved items. Set `status: analyzed` in `brief.md`. Offer to commit:
`git add -A && git commit -m "results: <video> — <main lesson>"`
