# bbb-lectures — MCP server for BigBlueButton lecture recordings

A local [Model Context Protocol](https://modelcontextprotocol.io) server that turns **BigBlueButton
(BBB) webinar recordings** into material an AI assistant can actually work with: screen frames, text
read from the screen (OCR), a speech transcript with uncertain words marked, and a report that links
what was said to what was shown.

Give the assistant playback links like `https://<bbb-server>/playback/presentation/2.3/<id>` and ask
it to summarize the lecture, collect the teacher's requirements, or find where a specific formula was
explained.

> The source code is private. This repository is a public showcase of the project.

## Highlights

- **Runs locally.** Speech recognition with Whisper on CPU, OCR with the engine built into Windows.
  No cloud APIs, no keys; recordings and transcripts stay on your machine.
- **Background queue.** Many recordings are processed one after another in a detached process that
  survives a restart of the MCP client; progress is available at any time.
- **Nothing gets lost.** Every *settled* change of the screen is captured (not frames at fixed
  intervals) — a single typed number or an opened dialog counts. Changed regions are cropped and
  upscaled ×2, so small numbers stay readable.
- **Honest about gaps.** The report flags minutes where there was sound but little recognized speech,
  and minutes where the screen changed without explanation.

## What you get for each recording

| Output | Contents |
|---|---|
| frames | a frame for every settled screen change + upscaled crops of the changed region |
| contact sheets | 12 frames per sheet with timestamps — skim an hour of lecture in a minute |
| screen text | new text that appeared on screen, by time (menus and UI noise filtered out) |
| transcript | readable paragraphs split by pauses; a phrase-by-phrase version marks uncertain words as `⟨word?⟩` |
| model comparison | two Whisper models side by side in 30-second windows, ⚠ where they disagree |
| report | teacher's remarks and requirements with the nearest frame and on-screen text, per-minute coverage, doubtful places, full chronology: frame → what appeared on screen → what was said |

## How it works

**Screen.** The screen-share video is read once per second; the cursor and compression noise are
removed with a median of neighbouring seconds. Changes are detected on a 40×40 px tile grid, and a frame
is saved when the screen has been calm for 2 s — the final state after typing.

**OCR.** Frames and crops are recognized in parallel; "new text" is text that hasn't appeared earlier
in the session (fuzzy matching tolerant to OCR noise).

**Speech.** Whisper with beam search, temperature fallback, VAD and protection against the typical
repetition loops on silence. A course-specific prompt and a correction dictionary fix terms the model
regularly mishears; the raw transcript is always kept. A silent audio track is detected and reported.

## Tools for the assistant

| Tool | What it does |
|---|---|
| `bbb_info` | what's in a recording without downloading it: title, date, duration, screen-share intervals, slides, chat |
| `bbb_process` | background processing of one or many links |
| `bbb_status` / `bbb_stop` | progress and output folders / stop (the next run resumes) |
| `bbb_sheet` | a contact sheet as an image |

## Requirements

- Windows 10/11 (OCR uses the engine built into Windows)
- Python 3.11+ (ffmpeg is bundled, nothing else to install)
- speech recognition runs on CPU with faster-whisper; no GPU or cloud keys needed
- any MCP client: Claude Code, Claude Desktop, Cursor, Cline, …

## Related projects

- [kompas-local](https://github.com/vf-engineering/kompas-local) — AI builds 3D parts and drawings in KOMPAS-3D
- [odt-notes](https://github.com/vf-engineering/odt-notes) — edits ODT/DOCX engineering reports via LibreOffice

## Contact

Interested in using it or in a demo — open an issue in this repository or write on X:
[@Vasiliypvm3b](https://x.com/Vasiliypvm3b).

## Disclaimer

This is a non-commercial educational project.
BigBlueButton is a trademark of BigBlueButton Inc. This project is not affiliated with, endorsed by or sponsored by BigBlueButton Inc.;
the name is mentioned only to describe compatibility.

© 2026 vf-engineering. All rights reserved.
