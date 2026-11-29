---
name: adapt-edits
description: Takes the user's feedback on a Darija script in any form (direct edits to script.md, [[notes]], a pasted edited version, or comments in chat like "too formal", "the hook is weak", "use hook B"), works out what changed and why, rewrites the rest of the script to match, and saves what it learns. Also finalizes a script when the user says it's ready. Use whenever the user reacts to a draft, e.g. "I changed the intro", "adapt the rest", "this part is boring", "final", "ready to record", "بدلت شي حوايج", "كمل الباقي بحال هكا", "سالينا".
---

# Adapt to the user's feedback, and learn from it

The user's feedback is the most valuable data this system has: it shows exactly how their voice differs from the draft. Your job has three parts:
1. Understand what they want, and why.
2. Carry it through the rest of the script.
3. Remember it, so the next draft needs less feedback.

**Keep it frictionless:**
- Never make the user wait on questions.
- Infer, act, and state your assumptions in the report, where they can correct them in a word.

**Tools:** `python3 tools/script_tools.py <command>` (use `python` on Windows). If Python isn't available, compare the files by reading them.

## Step 1: Collect the feedback
1. **Video folder.** Use the one the user names. Otherwise use the most recently modified folder in `videos/`.
2. **Gather every form of feedback the user gave:**
   - **Pasted text:** if they pasted an edited script or passage into the chat, write it into `script.md` first, replacing the matching part.
   - **Chat comments:** "too formal", "chapter 2 drags", "use hook B", "I like the ending". Each one is an instruction *and* a preference.
   - **File edits:** changes they made to `script.md` directly.
   - **`[[Notes]]`** in the script: instructions for that spot.
3. **Run the diff**, if the file changed:
   1. Find the latest AI snapshot, the highest N in `versions/vN-ai.md`.
   2. Copy `script.md` to `versions/vN-user.md`, using the same N. If that file exists, use `vN-user-2.md`, and so on.
   3. Run `python3 tools/script_tools.py diff videos/<folder>/versions/vN-ai.md videos/<folder>/script.md`.
   4. It shows each changed paragraph with word-level changes (`[-removed-]` `{+added+}`), the edit rate, the `[[notes]]`, and which untouched paragraphs come before and after the last edit.

## Step 2: Understand it
For every change or comment, note:
- **Category:** vocabulary/dialect · register/tone · rhythm/sentence length · cut/redundancy · added detail · structure/order · hook · transition/re-hook · humor · clarity · facts/accuracy · ending · story mode · personal voice.
- **Inferred reason**, and your confidence in it (high or low).
- **Pattern or one-off:**
  - A pattern applies elsewhere, in this script or in future ones.
  - A fact fix or a topic-specific change is a one-off.

Then look *across* the changes for patterns. For example:
- "Every time I wrote X, they wrote Y."
- "They cut every rhetorical question."
- "They split every sentence over ~15 words."

Then check each pattern against `brain/playbook.md`. Does it confirm a rule (evidence for) or contradict one?
- **Confirms:** evidence for, tagged with this video's context (from `brief.md`).
- **Contradicts:** don't just count it against the rule. Follow *When evidence disagrees: context first* in `brain/playbook.md`.
  - Did this rule come from a different kind of video (story mode, tone, topic, part of the script)?
  - If so, the rule probably needs a narrower scope, not a demotion.

**When a reason is ambiguous**, pick the most likely reading and act on it. Don't ask now.

## Step 3: Apply and adapt
**Scope.** Rewrite the parts that aren't reviewed yet:
- Paragraphs the user edited, and untouched paragraphs *before* their last edit, count as approved. Leave them exactly as they are.
- Untouched paragraphs *after* their last edit count as not reviewed. Adapt those.
- A chat comment about a specific part ("chapter 2 drags") applies to that part, even if it was approved before.
- A general comment ("too formal") applies to every paragraph that isn't approved.
- If continuity forces a change in an approved paragraph (for example, a fact they removed is referenced later), make the smallest change possible and mention it.

**How to adapt:**
- Apply every pattern, comment and `[[note]]`, in proportion. Don't rewrite good sentences just to look busy.
- **"Use hook B":** swap in that hook from `outline.md` and smooth the transition after it.
- **Structural changes:** fix later references, loops and payoffs, and update the loop tracker in `outline.md`.
- **Markers:** remove each `[[note]]` once it's handled. Keep facts, and keep `[تحقق]` markers unless resolved.

**Lint.** Run `python3 tools/script_tools.py lint videos/<folder>/script.md` and fix every real hit.

## Step 4: Learn (auto-applied, undoable)
Following the policy in `brain/playbook.md` (*How learning gets applied*), apply directly:
- **Lexicon** (`brain/lexicon.md`):
  - **Word swaps:** add to the right *Avoid* table as `avoid | use instead | note | videos/<folder> round N`.
  - **Expressions they introduced:** add to *Your expressions*.
  - **MSA or foreign terms they kept:** add to *Accepted terms*.
- **Playbook** (`brain/playbook.md`):
  - **New rules from patterns:** status `hypothesis`, concrete and testable, in the playbook format, with the next free ID. If they stated it as a rule ("never…", "always…"), use `user-rule`.
  - **Existing rules:**
    - Add evidence lines for or against, each tagged with this video's context.
    - For a contradiction, use the context-first procedure: narrow and split, demote, or mark `context?`.
    - Then promote or demote using the thresholds.
  - **Every new rule** gets an *Applies to* that matches the context it was learned in, unless the user stated it as a general rule. A lesson from one light culture video is not yet a lesson about all videos.
- **Channel** (`brain/channel.md` → *Learned*): channel-wide preferences such as how they address the viewer, persona, tone, length or story mode. Add each with its source.
- **Swipe file** (`brain/swipe-file.md`): the user's own lines that are great examples of their voice.

**Never:**
- make a rule from a one-off
- turn a fact correction into a style rule
- edit or delete a `user-rule` without asking

If `channel.md` says *Auto-learn: no*, propose these changes as a numbered list instead, and apply only what's approved.

## Step 5: Save and report
1. **Save.** Write the result to `script.md` and copy it to `versions/v(N+1)-ai.md`.
2. **Log it.** Append a round to `edits-log.md` in the video folder. If the log doesn't exist, create it from `.agents/skills/adapt-edits/resources/edits-log-template.md`. Record:
   - the edit rate
   - the patterns found
   - the assumptions made
   - what you adapted
   - the numbered *Learned* list, exactly as shown to the user, so that "undo N" can find it
3. **Update `brief.md`:** set `status: editing`.
4. **Commit locally.** If auto-commit is on: `git add -A && git commit -m "learn: <the main lesson in a few words>"`.
5. **Report.** Keep it short:
   - **What I changed in the rest:** grouped by which of their patterns each change follows.
   - **Assumptions:** "I read your cut in ¶5 as 'too formal'. If it was for another reason, tell me." Only include these when it matters.
   - **One question, only if needed:** when a contradiction was marked `context?`, ask the single question from the playbook's context-first procedure. The work never waits for the answer; the answer only decides the rule.
   - **Learned:** a numbered list, one line each, e.g. «1. لماذا → علاش (lexicon)» or «2. R-004 (hypothesis): cut rhetorical questions the next sentence answers».
   - "Say 'undo 2' to drop any of these."

## When the user says the script is final, or ready to record
1. **Learn from the last edits.** Run Steps 1, 2 and 4 on their latest changes. Skip Step 3: there's nothing left to adapt.
2. **Freeze it.** Copy `script.md` to `final.md`. Never edit `final.md` after this.
3. **Measure the whole edit.** Run `python3 tools/script_tools.py diff videos/<folder>/versions/v1-ai.md videos/<folder>/final.md`.
   - Record the edit rate as `v1_edit_rate` in `brief.md`, and set `status: final`.
   - Add the video's row to `brain/scoreboard.md`: date, folder, topic, story mode, words, v1 edit rate.
   - Tell the user how it compares to previous videos. This number falling is the proof that the system is learning.
4. **Credit what survived.** For each rule under *Rules applied* in `brief.md`, look at where it was applied and check those passages in the `v1-ai.md` → `final.md` diff.
   - **Survived unchanged or nearly unchanged:** add a `kept` evidence line (`~`) with this video's context tag. Silence is approval, worth half a signal.
   - **Heavily changed:** that was already counted during the edit rounds. Don't count it twice.
5. **Commit locally.**
6. **Tell them** that after publishing they can send the YouTube Studio numbers, or a screenshot of the retention graph, any time. ~7 days and 28 days after publishing are the most useful points.
