# Disk Cleanup Recommender

An AI-assisted tool that scans a folder, classifies files as
`SAFE_DELETE`, `REVIEW`, or `KEEP` using an LLM (Gemini), enforces a
rule-based safety layer, requires **human approval** before any action,
and generates a cleanup report (CSV + Markdown).

This was built for the **2-day AI Prototype Challenge**, UC-12 "Disk
Cleanup Recommender", as an example of a **Tool-Using Agent with a
Human Approval Gate**.

## Agent Loop

```
1. Scan disk
2. Extract metadata (size, age, extension)
3. Call LLM (Gemini) to classify each file
4. Validate classification (rule-based safety layer)
5. Ask human approval (Streamlit Approve/Reject buttons, or Discord bot)
6. Execute delete tool (move approved files to deleted/ recycle folder)
7. Generate report (CSV + Markdown)
```

No file is ever permanently deleted by default — approved files are
moved into a local `deleted/` recycle folder.

## Project Structure

```
disk-cleanup-recommender/
├── app.py                  # Streamlit UI (main entry point)
├── requirements.txt
├── README.md
├── prompts.md              # AI prompts used by the classifier
├── ai_usage_note.md         # Notes on AI usage in this project
│
├── data/
│   └── sample_disk/         # Sample folder to scan (logs, temp, backups, documents)
│
├── outputs/                  # Generated reports (CSV + Markdown)
│
├── src/
│   ├── scanner.py            # Disk scanner: walks a folder, collects metadata
│   ├── classifier.py         # AI classifier (Gemini + offline heuristic fallback)
│   ├── safety.py             # Rule-based safety layer (protected file types)
│   ├── deleter.py             # Moves approved files to deleted/ recycle folder
│   ├── report_generator.py    # CSV + Markdown report generation
│   └── discord_bot.py         # Optional Discord-based human approval gate
│
├── deleted/                   # Recycle folder for moved files (created at runtime)
└── tests/
    └── test_basic.py
```

## Setup

```bash
cd disk-cleanup-recommender
pip install -r requirements.txt
```

### (Optional) Configure Gemini API

```bash
export GEMINI_API_KEY="your-api-key-here"
```

If `GEMINI_API_KEY` is not set, the app automatically falls back to an
offline, rule-based heuristic classifier so it remains fully usable
without any API key. See `prompts.md` for details.

## Running the App (Streamlit UI — recommended)

```bash
streamlit run app.py
```

Then in the browser:

1. Enter a folder path (defaults to `data/sample_disk`)
2. Click **Scan Folder**
3. Click **Run AI Analysis**
4. Review each file's classification; for `SAFE_DELETE` files, click
   **Approve** or **Reject**
5. Click **Run Cleanup** once all `SAFE_DELETE` files have a decision
6. Download the generated CSV/Markdown report

## Running the Discord Bot (optional, alternative approval gate)

```bash
export DISCORD_BOT_TOKEN="your-bot-token"
export DISCORD_CHANNEL_ID="your-channel-id"
export SCAN_PATH="data/sample_disk"   # optional, defaults to data/sample_disk

python -m src.discord_bot
```

The bot will scan the folder, post a recommendation for each
`SAFE_DELETE` file, and wait for a human to reply `!approve` or
`!reject` before moving the file.

## Safety Layer

Regardless of the AI's recommendation, files with extensions
`.exe`, `.dll`, `.py`, `.docx`, `.pdf`, `.xlsx`, `.pptx`, `.sys`,
`.ini`, `.db` (and files inside `.git`, `node_modules`, `venv`, etc.)
are **never** classified as `SAFE_DELETE` — they are automatically
overridden to `KEEP`. See `src/safety.py`.

## Running Tests

```bash
pytest tests/
```

## Sample Data

`data/sample_disk/` contains a small sample folder tree:

```
sample_disk/
├── logs/
│   ├── app.log      (recent)
│   └── old.log      (~400 days old -> SAFE_DELETE)
├── temp/
│   ├── temp1.tmp    (~60 days old -> SAFE_DELETE)
│   └── temp2.tmp    (recent -> REVIEW)
├── backups/
│   └── backup_2023.zip  (~300 days old -> REVIEW)
└── documents/
    └── report.pdf   (protected extension -> KEEP)
```

## Tech Stack

| Component | Technology |
|---|---|
| Frontend | Streamlit |
| Backend | Python |
| AI | Gemini (gemini-2.5-flash), with offline heuristic fallback |
| Reports | CSV + Markdown |
| Testing | Pytest |
| Storage | Local files (recycle folder pattern) |
| Optional human approval | Discord bot |
