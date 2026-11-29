---
name: study-reference
description: Breaks down another creator's script or transcript (in any language, e.g. English, French, German, Arabic, Darija; timestamped or plain text) to extract the storytelling and retention techniques behind it, and saves them as ideas to test on this channel. Use when the user shares another creator's script, transcript or a video they admire, or says "analyze this script", "study this creator", "شوف هاد السكريبت", "حلل ليا هاد الفيديو".
---

# Study another creator

Learn the techniques, not the words. Nothing from a reference becomes a rule until one of this channel's own videos proves it.

## Step 1: Save the reference
1. **Get the transcript.** It's the one thing you need.
   - If the user gave a link and you can fetch the page or transcript, do that.
   - Otherwise ask only for the transcript text. On YouTube: open the description, click "Show transcript", and copy it.
   - **Any format works:**
     - **Best: a timestamped, sentence-level transcript** (YouTube's format). The timestamps give real timing.
     - **Fine: plain text.** Timing is then estimated from word counts.
     - **Word-level transcript:** merge it into sentences first.
   - Auto-generated captions often have no punctuation. Split them into sentences by meaning before analyzing.
   - **Any language works:** English, French, German, fusha, Darija, other dialects. You're studying technique, not words.
2. **Fill in the rest if you can:** the creator, the title, the length, how it performed (views compared with that channel's usual), and what the user likes about it. Use what they said and what you can see. Don't ask for these.
3. **Save** to `references/<creator>-<slug>/transcript.md`, with that information at the top.

## Step 2: Analyze
Write the analysis to `references/<creator>-<slug>/analysis.md`, using `.agents/skills/study-reference/resources/analysis-template.md`.
1. **Hook, sentence by sentence** (the first ~60 seconds):
   - What each sentence does: sets the scene, states the stakes, opens a loop, confirms the promise…
   - Which hook type it is.
2. **Structure map:**
   - The chapters, and where each loop opens and closes.
   - The spacing between re-hooks: in seconds if the transcript is timestamped, otherwise in words.
   - **Timestamped transcript:** run `python3 tools/script_tools.py transcript references/<folder>/transcript.md` (add `--duration <length>` if known). It gives the real speaking pace, the exact text of the first 30 and 60 seconds, and the pace per minute.
   - **Plain text:** use `python3 tools/script_tools.py stats`, and `timeline --duration <length>` if you know the length.
3. **Devices:** each specific technique, with a short quote and why it works.
4. **Rhythm:** sentence and paragraph length, questions, direct address (from `stats`).
5. **Voice and persona,** and how they handle facts, numbers and sources.
6. **Ending and CTA.**
7. **What doesn't fit this channel** (persona, audience, Darija rhythm), and why.
8. **Transfer:** for the 3–5 best techniques, show how each would sound in *our* Moroccan Darija narration.
   - Write a new example line, in our voice, about a *different* topic.
   - Never translate or copy their lines.
   - **Language-bound techniques** (wordplay, rhymes, a rhythm that only works in their language): put them under *Doesn't fit*, unless there is a real Darija equivalent.
9. **Darija phrasing** (only for references in Moroccan Darija):
   - Note the natural spoken phrasing worth learning: transitions, re-hook phrases, ways of explaining, how they handle foreign terms and numbers.
   - These are *their* words, not the user's voice, so they go to the swipe file as phrasing to try. They never go to *Your expressions*.
   - For references in other Arabic dialects, never borrow vocabulary: the lexicon's other-dialect table applies.

## Step 3: Learn (auto-applied, undoable)
Apply directly. `to-test` entries are ideas, not rules, so they're safe to add without asking.
1. **Playbook "To test":** each technique as a concrete rule in the playbook format, with status `to-test` and source `references/<folder>`.
   - If the playbook already has the technique, add this reference as a supporting source instead.
2. **Swipe file:** structural patterns, as templates. Never their sentences.
3. **Darija phrasing** (Darija references only): add to the swipe file under *Darija phrasing from references (to try)*, with the source. If the user later keeps one of these phrases in their own edits, it becomes theirs.

If `channel.md` says *Auto-learn: no*, propose these first instead.

Then:
1. If auto-commit is on: `git add -A && git commit -m "reference: <creator> — <main technique>"`.
2. **Report:**
   - the 3 most interesting techniques, one line each
   - the numbered *Learned* list, ending with "Say 'undo N' to drop any of these."

`/write-script` can pick one `to-test` technique as a video's experiment. That is how ideas from references get tested on this channel.
