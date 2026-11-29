# References

Scripts and transcripts from other creators, in any language, studied by `/study-reference`.
You don't have to create anything here: give a YouTube link, paste a transcript, or name a file, and the AI makes the folder.

## One folder per video
```
references/
└── <creator>-<video-slug>/
    ├── transcript.md      the transcript, with title, creator, length and performance at the top
    ├── transcript.srt     your original file if you gave one (.srt / .vtt / .json), kept unchanged
    ├── notes.md           optional: your notes in your own words (why you like it, what to steal)
    ├── info.json          from a YouTube link: title, views, likes, chapters, and views vs. the channel median
    ├── comments.md        from a YouTube link: top comments (what viewers reacted to)
    └── analysis.md        written by the AI: hook breakdown, structure, techniques, what fits and what doesn't
```

## What to give it
- **Easiest: YouTube links,** one or several, or a channel. With [yt-dlp](https://github.com/yt-dlp/yt-dlp) installed, it downloads captions, chapters, description, top comments and the channel's view baseline itself.
  - With several links, it also writes `_compare-<date>-<topic>.md`: what the videos share, and what the strongest ones do differently.
- **Otherwise, the transcript is the only thing required.**
  - **Best:** anything with timestamps: YouTube's "Show transcript" text, `.srt`, `.vtt`, or JSON (youtube-transcript-api, YouTube json3, Whisper). It then measures real timing: pace, hook length, re-hook spacing.
  - **Plain text** also works.
- **Optional but valuable:**
  - **Why you like it.** The analysis focuses there first.
  - **How it performed,** e.g. "4x their usual views". An outlier counts as stronger evidence. This is automatic for YouTube links.
  - **The video length.**

Techniques found here go into `brain/playbook.md` as `to-test`, never straight in as rules. Only your own videos can prove them.
