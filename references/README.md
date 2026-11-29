# References

Scripts and transcripts from other creators, in any language, studied by `/study-reference`.
You don't have to create anything here: paste a transcript in the chat, or name a file, and the AI makes the folder.

## One folder per video
```
references/
└── <creator>-<video-slug>/
    ├── transcript.md      the transcript, with title, creator, length and performance at the top
    ├── transcript.srt     your original file if you gave one (.srt / .vtt / .json), kept unchanged
    ├── notes.md           optional: your notes in your own words (why you like it, what to steal)
    └── analysis.md        written by the AI: hook breakdown, structure, techniques, what fits and what doesn't
```

## What to give it
- **Required:** the transcript.
  - **Best:** anything with timestamps: YouTube's "Show transcript" text, `.srt`, `.vtt`, or JSON (youtube-transcript-api, YouTube json3, Whisper). It then measures real timing: pace, hook length, re-hook spacing.
  - **Plain text** also works.
- **Optional but valuable:**
  - **Why you like it.** The analysis focuses there first.
  - **How it performed,** e.g. "4x their usual views". An outlier counts as stronger evidence.
  - **The video length.**

Techniques found here go into `brain/playbook.md` as `to-test`, never straight in as rules. Only your own videos can prove them.
