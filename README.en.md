<p align="center">
  <img src="docs/images/banner.png" alt="meeting-agent: turn a meeting recording into Word minutes" width="100%">
</p>

<h1 align="center">meeting-agent</h1>
<p align="center"><b>Turn a meeting recording into Word meeting minutes, with a task table</b></p>

<p align="center">
  <a href="README.md">Tiếng Việt</a> · English
</p>

---

You have a recording of a meeting (from a phone, Zoom or Google Meet) and you want clean
minutes: a summary, the decisions, and a table of **who does what by when**.

`meeting-agent` does that in three steps on Mac or Windows, and the person running it does not
need to code.

```
  Recording               Transcript                     Word minutes
 (.m4a / .mp3 / .wav) ──► with timestamps        ──►     (summary + task table)
                          (Google Speech-to-Text)        (written by the AI you already use)
```

The minutes are written by the chat AI the user already has (ChatGPT, Claude, Gemini, including
free plans) by copy and paste, so there is no extra LLM API cost.

The user guides and the transcription defaults are in **Vietnamese** (`vi-VN`), because the
tool was built for Vietnamese teams. The language is one constant in `transcribe.py`.

## What it does

- **Transcription:** `transcribe.py` cuts long audio into short chunks with a bundled ffmpeg
  (`imageio-ffmpeg`), sends them to Google Speech-to-Text v2 and writes a timestamped
  transcript. No Cloud Storage bucket and no separate ffmpeg install are needed.
- **Minutes:** `prompts/prompt-bien-ban.txt` is the prompt that tells an AI how to write the
  minutes in a fixed Markdown format, including the task table.
- **Word export:** `make_bienban.py` turns that Markdown into a `.docx` file using only the
  Python standard library (headings, bold, lists and tables).
- **Optional Gantt:** `push_to_gantt.py` reads the task table and writes it into a Google Sheet
  Gantt chart through `gspread`.
- **One-click launchers:** `Chay tren Mac.command` and `Chay tren Windows.bat` open a menu, set up
  the virtual environment on first run, and accept a recording dragged onto the window.
- **Agent mode:** with Claude Code, Cursor or Codex, open the folder and say "make minutes from
  this recording". [AGENTS.md](AGENTS.md) tells the agent to run the whole flow itself:
  transcribe, write `bienban.md`, export Word.

## Quick start

1. Create a Google Cloud service account key (`key.json`) with Speech-to-Text enabled:
   [docs/01-tao-google-cloud.md](docs/01-tao-google-cloud.md) (step by step, with screenshots).
2. Install Python, then double-click the launcher for your system:
   [docs/02-cai-dat.md](docs/02-cai-dat.md).
3. Choose **1** to transcribe, paste the transcript and the prompt into your AI, save its answer
   as `bienban.md`, then choose **2** to export Word: [docs/03-su-dung.md](docs/03-su-dung.md).

To see the output without a recording, choose **2** and drop in `examples/bienban-mau.md`.

From a terminal:

```bash
bash setup.sh                                  # or setup.bat on Windows
./.venv/bin/python transcribe.py "meeting.m4a" # -> transcripts/meeting.txt
./.venv/bin/python make_bienban.py bienban.md  # -> bienban.docx
./.venv/bin/python push_to_gantt.py bienban.md --sheet <SHEET_ID>   # optional
```

## Project layout

```
meeting-agent/
├── AGENTS.md / CLAUDE.md     # Instructions for AI coding agents to run the whole flow
├── Chay tren Mac.command     # Mac launcher (menu: transcribe / Word / Gantt)
├── Chay tren Windows.bat     # Windows launcher (also accepts a dropped recording)
├── transcribe.py             # Recording -> timestamped transcript (Google Speech-to-Text v2)
├── make_bienban.py           # Markdown minutes -> .docx, standard library only
├── push_to_gantt.py          # Optional: task table -> Google Sheet Gantt
├── prompts/prompt-bien-ban.txt
├── examples/                 # Sample transcript and minutes (made-up data)
├── docs/                     # Setup and usage guides with screenshots
└── setup.sh / setup.bat      # Creates .venv and installs requirements
```

## Privacy

- `key.json`, recordings and transcripts are private. `.gitignore` already keeps them out of Git.
- Audio is sent to Google only for speech recognition.
- Never share `key.json`.

## Cost

Google Speech-to-Text gives 60 free minutes a month; after that Google bills per minute. Writing
the minutes uses the AI the user already has, so it adds no cost.

## License

[MIT](LICENSE)
