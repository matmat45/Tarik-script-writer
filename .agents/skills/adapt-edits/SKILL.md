---
name: adapt-edits
description: Learns from the user's edits and feedback on a Darija script, rewrites the parts they haven't reviewed yet in the same way, and proposes new style rules and word choices for their approval. Also finalizes a script when the user says it is ready. Use after the user edits script.md, leaves [[notes]], or says things like "I changed the intro, adapt the rest", "too formal", "this is final", "ready to record", "بدلت شي حوايج", "كمل الباقي بحال هكا", "سالينا".
---

# Adapt to the user's edits, and learn from them

The user's edits are the most valuable data this system has: every change shows how their voice differs from the draft. Your job has three parts:
1. Understand exactly what changed, and why.
2. Carry those changes through the parts of the script they haven't reviewed yet.
3. Turn *repeated* patterns into rules, with their approval.

**Tools:** `python3 tools/script_tools.py <command>` (use `python` on Windows). If Python isn't available, do the comparison by reading both files.

## Step 1: Find what changed
1. **Video folder.** Use the one the user names. Otherwise use the most recently modified folder in `videos/`. Confirm it in one line.
2. **Latest AI snapshot.** Take the highest N in `versions/vN-ai.md`.
3. **Save the user's version.** Copy `script.md` to `versions/vN-user.md`, using the same N. If that file already exists, use `vN-user-2.md`, and so on.
4. **Run the diff:** `python3 tools/script_tools.py diff videos/<folder>/versions/vN-ai.md videos/<folder>/script.md`. It shows:
   - every changed paragraph, with word-level changes (`[-removed-]` `{+added+}`)
   - the edit rate
   - the user's `[[notes]]`
   - which untouched paragraphs come before and after the last edit
5. **Add the other feedback:** anything the user said in the chat, plus every `[[note]]`. A note is an instruction for that spot.

## Step 2: Understand each change
For every changed paragraph, note:
- **What changed:** one short line.
- **Category:** vocabulary/dialect · register/tone · rhythm/sentence length · cut/redundancy · added detail · structure/order · hook · transition/re-hook · humor · clarity · facts/accuracy · ending · personal voice.
- **Inferred reason.**
- **Pattern or one-off:**
  - A pattern applies elsewhere, in this script or in future ones.
  - A fact fix or a topic-specific change is a one-off.
- **Confidence in your reading:** high or low.

Then look *across* the changes for patterns. For example:
- "Every time I wrote X, they wrote Y."
- "They cut every rhetorical question."
- "They split every sentence over ~15 words."
- "They removed my moralizing last lines."

Then check each pattern against `brain/playbook.md`. Does it **confirm** a rule (evidence for) or **contradict** one (evidence against)?

## Step 3: Ask only what you can't infer
Send ONE message containing:
1. **A short summary** of what they changed, grouped by pattern, not line by line.
2. **Numbered questions**, only for low-confidence reasons, answerable in a word. For example:
   "3. You removed «…». Was it (a) too formal, (b) not accurate, (c) too long, (d) something else?"
3. **The scope.** For example:
   "You edited ¶1–¶9 and left ¶10–¶31 untouched. I'll treat ¶10–¶31 as not reviewed yet and adapt them, and keep ¶4 and ¶6 exactly as you left them. Correct?"
   - Use the diff's before/after lists.
   - Default: untouched paragraphs before the last edit are approved; those after it are not reviewed yet.

If every reading is high-confidence and the scope is obvious, skip the questions. Say what you assumed and continue.

## Step 4: Adapt the rest
Rewrite the not-yet-reviewed paragraphs, applying every pattern and `[[note]]`.

**Leave these alone:**
- Never change paragraphs the user edited or approved.
- If continuity forces a change (for example, a fact they removed is referenced later), make the smallest change possible and point it out.

**Apply patterns in proportion.** If they shortened long sentences in the intro, shorten the long sentences everywhere. Don't rewrite good sentences just to look busy.

**Structural changes.** If they moved or cut a chapter:
- Fix the later references, loops and payoffs.
- Update the loop tracker in `outline.md`.

**Markers:**
- Remove each `[[note]]` once it's handled.
- Keep the facts, and keep `[تحقق]` markers unless the user resolved them.

**Lint.** Run `python3 tools/script_tools.py lint videos/<folder>/script.md` and fix every real hit.

## Step 5: Save and report
1. **Save.** Write the result to `script.md`, then copy it to `versions/v(N+1)-ai.md`.
2. **Log it.** Append a round to `edits-log.md` in the video folder. If the log doesn't exist, create it from `.agents/skills/adapt-edits/resources/edits-log-template.md`. Record:
   - the edit rate
   - the patterns found
   - the user's answers
   - what you adapted
3. **Update `brief.md`:** set `status: editing`.
4. **Tell the user** what you changed in the rest, grouped by which of their patterns each change follows. Keep it short, and flag anything you weren't sure about.

## Step 6: Propose what to learn
Propose everything as **one numbered list**, which the user can approve with "ok", "ok except 2", and so on.

**Lexicon** (`brain/lexicon.md`):
- **Word swaps:** add each to the right *Avoid* table as `avoid | use instead | note | videos/<folder> round N`.
- **Expressions they introduced:** add to *Your expressions*.
- **MSA or foreign terms they kept:** add to *Accepted terms*.

**Playbook** (`brain/playbook.md`):
- **New rules:**
  - status `hypothesis`
  - or `user-rule` if they stated it as a rule ("never…", "always…")
  - each one concrete and testable, written in the playbook's format, with the next free ID
- **Existing rules:** add evidence lines for or against, then promote or demote using the thresholds at the top of the playbook.

**Swipe file** (`brain/swipe-file.md`): the user's own lines that are great examples of their voice (hooks, re-hooks, explanations, endings).

**Never:**
- propose a rule from a one-off
- turn a fact correction into a style rule

Apply only what was approved. Then offer to commit:
`git add -A && git commit -m "learn: <the lesson in a few words>"`

## When the user says the script is final, or ready to record
1. **Learn from the last edits.** Run Steps 1–3 and Step 6 on their latest changes. Skip Step 4: there's nothing left to adapt.
2. **Freeze it.** Copy `script.md` to `final.md`. Never edit `final.md` after this.
3. **Measure the whole edit.** Run `python3 tools/script_tools.py diff videos/<folder>/versions/v1-ai.md videos/<folder>/final.md`.
   - Record its edit rate as `v1_edit_rate` in `brief.md`, and set `status: final`.
   - Add the video's row to `brain/scoreboard.md`: date, folder, topic, words, v1 edit rate. The metrics come later.
   - This number falling over time is the proof that the system is learning. Tell the user how it compares to previous videos.
4. **Remind them** to run `/log-results` after publishing, once there are ~7 days of data, and again at 28 days.
