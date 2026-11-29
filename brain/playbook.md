# Playbook: learned rules

Rules learned from your edits, your results and other creators. Every skill reads this before writing.

**Priority when things conflict:**
**user-rule > proven > tested > style-guide > hypothesis > to-test**
Your direct instruction in the moment beats everything.

## How learning gets applied (auto-learn)
The AI applies lessons as it goes, without asking first.

**After each round of learning:**
1. It shows a short numbered **"Learned"** list.
2. It commits the changes locally.
3. You can say **"undo 2"** to reverse any item.

**Safeguards that make this safe:**
- New rules always start as `hypothesis`, the weakest level. They are applied only where they fit, and they need more evidence to rise.
- `user-rule` is used only for something you stated as a rule ("always…", "never…", "I don't want…").
- Promotions and demotions follow the thresholds below. They are mechanical, not a matter of opinion.
- A fact correction, or a change specific to one topic, never becomes a style rule.

**These changes still need your OK:**
- editing or deleting a `user-rule`
- rewriting `house-style.md`

`/consolidate` asks before doing either.

If `channel.md` sets *Auto-learn: no*, every change is proposed first instead.

## Statuses and thresholds
| Status | Meaning | How a rule gets here |
|---|---|---|
| `user-rule` | You said so | You stated it as a rule. Data can question it; only you can change it. |
| `proven` | Works on this channel | Applied in ≥ 3 published videos with retention at or above channel average at the relevant moment, and no unresolved evidence against it |
| `tested` | Probably works | ≥ 2 independent signals agree: the same edit pattern in 2 different scripts, or 1 edit pattern plus 1 good result |
| `hypothesis` | Worth applying | 1 signal: one edit pattern or one result |
| `to-test` | An idea, not evidence | From a reference or a suggestion, not yet tried here |
| `retired` | Doesn't work, or replaced | ≥ 2 signals against it, you rejected it, or it graduated to `house-style.md` |

- **Evidence against:** one signal against → note it. Two signals against → demote one level (`hypothesis` and `to-test` go straight to `retired`).
- **Evidence ranks:** your published results > your edits > other creators.
- **No baseline, no promotion from numbers.** Until ≥ 3 videos are analyzed, retention numbers are recorded as evidence but don't count toward a promotion: one video has nothing to compare against. Viewer comments count at any time.
- **Kept unchanged = half a signal.** When a script goes final and the passages where a rule was applied survived the user's edits, the rule gets a `kept` evidence line (`~`).
  - Two `kept` lines count as one signal.
  - `kept` lines alone never create a rule; they only support rules that already exist.

## When evidence disagrees: context first
A rule can be right for one kind of video and wrong for another. So before counting evidence *against* a rule, check the context.

Every evidence line carries the video's **context tag**: `[story mode · tone · topic type · part of the script]`, e.g. `[investigation · serious · economy · hook]`. `brief.md` records each video's tag.

When new evidence contradicts a rule:
1. **Compare contexts.** Put the context of the new evidence next to the contexts of the rule's supporting evidence.
2. **Different contexts explain it** (e.g. the rule came from serious investigations; this was a light culture topic):
   - Don't demote the rule.
   - Narrow its *Applies to* to the context where it worked.
   - Create a new `hypothesis` rule for the new context, and cross-reference the two ("see R-00X").
   - Both stay active, each in its own context.
3. **Same context:** this is genuine evidence against. Apply the demotion thresholds.
4. **Unclear:**
   - Keep the rule, add the evidence line, and mark the status `· context?` (e.g. `hypothesis · context?`).
   - Ask the user one short question at the end of the report, e.g. "In video 1 you kept the long build-up; here you cut it. Is that because this topic is lighter, or have you changed your mind?"
   - Their answer settles it: a different context → step 2; a changed mind → demote, or retire if they say so.
   - Until it's settled, a `context?` rule is applied only where the context matches its supporting evidence.

Results follow the same logic: a retention drop counts against a rule only in the context where it happened.
- **Never style evidence:** a fact correction or a topic-specific change.
- **Rule quality:** each rule is one concrete, testable sentence.
  - Good: «Cut rhetorical questions that the very next sentence answers.»
  - Bad: «Make it more engaging.»
- **Size:** keep ≤ 40 active rules. `/consolidate` merges, prunes, and graduates proven rules to `house-style.md`.

## Rule format
```
### R-001: Short name
- **Rule:** one concrete, testable sentence
- **Why:** the reason
- **Applies to:** hook | setup | structure | re-hooks | sentences | vocabulary | tone | facts | ending | all (plus a story mode or topic limit, if any, e.g. "hook · investigation mode")
- **Status:** hypothesis   (add "· context?" while a contradiction is unresolved)
- **Evidence:**
  - + 2026-12-01 · edit · videos/2026-12-01-slug round 1 · [investigation · serious · economy · hook]: what happened
  - ~ 2026-12-03 · kept · videos/2026-12-01-slug · [investigation · serious · economy · hook]: applied in ¶1–3, survived unchanged to final
  - − 2026-12-20 · result · videos/2026-12-15-slug · [rise and fall · light · culture · hook]: what happened
  - · 2026-12-21 · context-split · videos/2026-12-15-slug round 1 · [rise and fall · light · culture · hook]: narrowed to serious topics, see R-012
```
`+` = for, `−` = against, `~` = kept unchanged (half a signal), `·` = recorded but doesn't count (numbers before there's a baseline, a context split, a note).
IDs only go up (R-001, R-002…). Never reuse an ID, even for a retired rule.

## Active rules
_(none yet: they appear as you edit scripts and log results)_

## To test
_(ideas from references, not yet tried here. `/write-script` picks at most one per video as an experiment)_

## Retired
_(kept so the system doesn't re-learn wrong lessons)_
