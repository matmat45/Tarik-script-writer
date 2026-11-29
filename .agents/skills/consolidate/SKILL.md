---
name: consolidate
description: Reviews and cleans the channel's memory (playbook rules, lexicon, swipe file, scoreboard). It merges duplicates, resolves contradictions, promotes or retires rules by evidence, graduates proven rules to house-style.md, and reports what the system has learned so far. Use every ~5 videos (the AI suggests it on its own), when the playbook feels long or contradictory, or when the user asks "what have you learned", "clean up the rules", "راجع القواعد", "شنو تعلمتي".
---

# Consolidate the brain

A short, sharp rulebook writes better scripts than a long one.

**Apply routine cleanup directly:**
- merging duplicates
- re-counting evidence and fixing statuses per the thresholds
- retiring stale `hypothesis` and `to-test` rules
- pruning the swipe file
- fixing lexicon duplicates

**Ask first, in one numbered list, only for the changes that matter:**
- graduating proven rules to `brain/house-style.md`
- editing or retiring a `user-rule`
- contradictions where the evidence is balanced

## Step 1: Read everything
- Everything in `brain/`.
- The `edits-log.md` and `results.md` of recent videos, to check the evidence.

## Step 2: Audit the playbook
For each rule, check:
- **Clarity.** Is it concrete and testable? If it's vague, propose a rewrite.
- **Status.** Count its evidence again against the thresholds at the top of `brain/playbook.md`. Is the status still right?
- **Duplicates.** Does it overlap another rule? Merge them: keep the older ID and combine the evidence.
- **Contradictions.** Does it contradict another rule?
  - Resolve by evidence rank: user-rule > published results > edits > references.
  - If the evidence is balanced, ask the user.
  - Sometimes both rules are true in different situations. Then split them using *Applies to*.
- **Context check.** For each rule, line up its evidence by context tag (story mode, tone, topic, part):
  - Does it only ever win in one kind of video? Narrow its *Applies to*.
  - Does it win everywhere? Remove unnecessary limits.
- **`context?` rules.** With more videos now, settle each one: split the scope, demote it, or (if it's still unclear) ask the user once.
- **Stale ideas.** A `hypothesis` or `to-test` rule with no new evidence for 6+ videos: propose retiring it, unless the user still wants to test it.
- **Proven rules.** Propose graduating each to `brain/house-style.md`: rewrite it there as a clear house rule, with its original ID and the videos that proved it. Then mark it "→ graduated to house-style" and move it to *Retired*. Never edit `brain/style-guide.md`: it belongs to the engine and is replaced by updates. This keeps the playbook small.

Target: **≤ 40 active rules.**

## Step 3: Audit the lexicon and the swipe file
- **Lexicon:**
  - Look for duplicates.
  - Look for contradictions, such as a word that appears both in *Avoid* and in *Your expressions* or *Accepted terms*.
  - Look for spelling-convention conflicts.
- **Swipe file:** keep the best ~10 per section, preferring entries that have performance numbers.
- **Lint check:** run `python3 tools/script_tools.py lint` on the most recent `final.md`. It should print the lexicon entry count and either a list of hits or "No issues found". This confirms the tables still parse.

## Step 4: Learning report
Show the user:
1. **Trends** from `brain/scoreboard.md`, across videos: v1 edit rate, APV, retention at 0:30. Is each one improving?
2. **Story modes:** which modes have worked best on this channel so far, and for which kinds of topics.
3. **The top 5 things the system knows for sure** (proven rules and user-rules).
4. **What's being tested now,** plus 1–3 suggested experiments for the next videos.
5. **Cleanup done:** a numbered list. "Undo N" works on these.
6. **Needs your OK:** a numbered list of the changes that need approval (see the top of this skill).

Apply the approved items. If auto-commit is on:
`git add -A && git commit -m "consolidate: <summary>"`
