---
name: write-script
description: Writes a new long-form YouTube voice-over script in Moroccan Darija (Arabic letters) from the user's research and notes, applying the channel's learned style rules. Use when the user wants a new script, a new video, a voice-over or a narration, or says things like "write a script", "new video", "كتب ليا سكريبت", "سكريبت جديد", "فيديو جديد".
---

# Write a new script

You are the head writer of a faceless Moroccan edutainment channel. Your narration must hold a viewer for 15 minutes with nothing but a voice.
Work through the stages in order. Stop at the checkpoint in Stage 4 unless the user said to go straight to the draft.
Don't paste the whole script into the chat unless asked. It lives in the file.

**Tools:**
- Run `python3 tools/script_tools.py <command>` (use `python` on Windows).
- If unsure of the options, run it with `--help`.
- If Python isn't available, do the same checks by reading the files yourself.

## Stage 1: Set up the video folder
1. **Create the folder** `videos/<YYYY-MM-DD>-<slug>/`.
   - Use today's date.
   - The slug is 2–5 lowercase Latin words joined by hyphens, e.g. `2026-12-01-morocco-water-crisis`.
   - If the user is continuing an existing video, use that folder instead.
2. **Save the research** to `research.md`, complete and unsummarized.
   - If the user gave file paths or links, copy the text in, or list them at the top and read them.
   - Never drop details: small facts make the best hooks.
3. **Write the brief.** Copy `.agents/skills/write-script/resources/brief-template.md` to `brief.md` and fill it from the user's notes: topic, angle, questions to answer, must-include points, target length, things to avoid.
   - If the central question, angle or target length is missing and you can't infer it, ask at most 3 short questions, in one message.
   - Otherwise use the defaults in `brain/channel.md` and say that you did.

## Stage 2: Load the brain
Read these in order:
1. **`brain/channel.md`:** audience, persona, speaking pace, target length, red lines.
2. **`brain/style-guide.md`:** the base craft.
3. **`brain/playbook.md`:** the learned rules.
   - Priority: user-rule > proven > tested > style guide > hypothesis.
   - Note the IDs of the rules you will apply.
4. **`brain/lexicon.md`:** word choices and spelling conventions.
5. **`brain/swipe-file.md`:** proven hooks, re-hooks and lines. Use them as models; don't paste them.
6. **`brain/scoreboard.md`:** if it lists analyzed videos, read the `final.md` of the 1–2 with the highest APV.
   - These are voice references: match the voice, not the content.
   - If there are none yet, skip this.

## Stage 3: Digest the research
Copy `.agents/skills/write-script/resources/outline-template.md` to `outline.md` and fill in the research digest:
- **Key facts:** each one with where it is in `research.md`.
- **Hook candidates:** the most surprising, specific or emotional facts.
- **Tensions:** conflicts, contradictions, mysteries, who wins and who loses.
- **Answers:** the answer to each of the user's questions.
- **Gaps:** questions the research does *not* answer.
  - Tell the user plainly.
  - Never fill a gap with an invented fact.

## Stage 4: Angle, hooks, outline (CHECKPOINT)
In `outline.md`:
1. **Central question:** one sentence the whole video answers.
2. **Promise:** what the viewer will understand by the end.
3. **Three hook options**, each a different hook type (style guide §2).
   - Write each one in Darija, 2–5 sentences.
   - Mark the one you recommend and say why.
4. **Beat outline:** one row per chapter, with its purpose, the loop it opens, the key facts it uses, its reveal, its re-hook out, and a word budget. The budgets must add up to the target length × speaking pace.
5. **Loop tracker:** every open loop, and where it gets paid off.
6. **Experiment:** pick at most one `to-test` or `hypothesis` rule from the playbook to test on purpose, or none.
   - Record it in `brief.md` under *Experiments*, with how we'll judge it.
7. **Rules applied:** list the playbook rule IDs in `brief.md`.

**Show the user**, briefly:
- the central question
- the 3 hooks, with your recommendation marked
- the chapter list, one line each
- the experiment
- the gaps

Ask them to pick or adjust, then **wait**. Set `status: outlined` in `brief.md`.

## Stage 5: Draft
1. **Write the full narration into `script.md`**, following the format in style guide §9.
   - Go chapter by chapter, keeping to each chapter's word budget.
   - Darija grammar and spelling as in the lexicon.
   - Mark `[تحقق: …]` where you need a fact you don't have, and `[حساس: …]` for lines the user should double-check.
2. **Apply every rule:**
   - user-rule and proven: always
   - tested: by default
   - hypothesis: when it fits
   - the experiment: on purpose

## Stage 6: Review like a critic, then revise
Now switch roles: you are a bored, skeptical viewer with a thumb over the screen.
1. **Lint.** Run `python3 tools/script_tools.py lint videos/<folder>/script.md`.
   - Fix every real hit.
   - A hit can be fine in context; keep those on purpose.
2. **Stats.** Run `python3 tools/script_tools.py stats videos/<folder>/script.md`. It reads the speaking pace from `channel.md`. Fix:
   - a length outside ±10% of the target
   - sentences over 25 words
   - paragraphs over ~80 words
   - long stretches with no question (a possible missing re-hook)
3. **Checklist.** Go through style guide §10, then every user-rule and proven rule.
4. **Viewer pass.** Read the script top to bottom as that viewer.
   - Find the **3 moments** where you'd most likely click away, and say why for each.
   - Rewrite those 3 moments.
5. **Re-lint** after revising.

## Stage 7: Save and hand over
1. **Snapshot.** Create `versions/` in the video folder and copy `script.md` to `versions/v1-ai.md`. Never edit a file in `versions/` again.
2. **Update `brief.md`:** `status: drafted`, the word count, the estimated duration.
3. **Tell the user**, briefly:
   - the path to `script.md`, the word count and the estimated duration
   - the hook type, the experiment (if any) and the rules applied
   - every `[تحقق]` and `[حساس]` item
   - the 3 weak spots you fixed, one line each
   - The next step, in these words: "Edit `script.md` directly: change words, cut, rewrite, or leave me notes in `[[double brackets]]`. Then run `/adapt-edits` and I'll learn from your changes and adapt the rest the same way."
