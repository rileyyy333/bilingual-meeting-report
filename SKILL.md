---
name: bilingual-meeting-report
description: >-
  Analyze mixed Chinese-Vietnamese meeting audio recordings (weekly meetings / 周会 or monthly meetings / 月会),
  generate a structured bilingual (Chinese & Vietnamese / 中越双语) post-meeting report, and publish it to Google Docs.
  Use whenever the user uploads or references a meeting recording, asks to summarize or translate a weekly or monthly meeting,
  or asks to create a bilingual Chinese-Vietnamese meeting report.
---

# Bilingual Meeting Report (中越双语会后报告 Agent)

Convert mixed Chinese-Vietnamese meeting recordings into structured, professional bilingual (Chinese & Vietnamese) post-meeting reports and publish them to Google Docs.

## Workflow

### 1. Identify Meeting Type & Context
Determine from the user's message, filename, or audio content:
- **Meeting Type**:
  - **Weekly Meeting (周会 / Cuộc họp tuần)** — use [weekly-template.md](./references/weekly-template.md)
  - **Monthly Meeting (月会 / Cuộc họp tháng)** — use [monthly-template.md](./references/monthly-template.md)
- **Date / Period**: e.g., `2026-12-19 (第51周)` or `2026年12月月会`.
- **Target Google Doc**:
  - By default, create a **new** Google Doc with a clear title such as `[周会报告] 2026-12-19 中越双语会议纪要 | Báo cáo họp tuần`.
  - If the user provides an existing Google Docs URL/ID, update that document instead (ask whether to append or replace if ambiguous).

### 2. Read & Analyze the Audio Recording
- **Local audio file** (`.mp3`, `.m4a`, `.wav`, `.ogg`, `.aac`, `.flac`, etc.): call `read_file` directly on the audio file path.
- **Google Drive link / file**: use the `gdrive` skill/CLI to download the audio file to the scratch directory first, then call `read_file` on the downloaded file.
- **If the audio is very long or `read_file` cannot load it completely**: if `gemini-api` CLI is configured, you may use `gemini-api files upload <path> --wait` + `gemini-api analyze` / `transcribe`; otherwise inform the user if the file exceeds size limits and ask to split it.
- **Listening & Extraction Rules**:
  - Meetings contain **mixed Mandarin Chinese and Vietnamese** (including live translation or code-switching). Capture the full meaning from both languages without losing details.
  - Extract concrete facts: speakers/roles (if identifiable), decisions, numbers/KPIs, blockers, and action items (owner + deadline).
  - **Never invent** missing names, dates, numbers, or decisions. Mark unclear audio segments as `[听不清 / Không rõ]` and unconfirmed owners/dates as `[待确认 / Cần xác nhận]`.

### 3. Draft the Bilingual Report (Markdown)
- Write the report to a local `.md` file in the scratch directory first (e.g., `report-YYYY-MM-DD.md`).
- Follow the matching template in `./references/`:
  - [weekly-template.md](./references/weekly-template.md) for 周会
  - [monthly-template.md](./references/monthly-template.md) for 月会
- **Bilingual Formatting Standards**:
  - Keep Chinese and Vietnamese paired cleanly (parallel sections or bilingual tables) so both Chinese and Vietnamese stakeholders can read effortlessly.
  - Use natural, professional business Vietnamese and Chinese—avoid literal word-for-word translation.
  - Keep numbers, dates, project names, and proper nouns 100% consistent across both languages.

### 4. Publish to Google Docs
Use the `gdocs` skill/CLI (already connected to the user's Google account):
1. Create a new Google Doc from the Markdown file:
   ```powershell
   gdocs mutate import-md "<path-to-report.md>" --title "<Document Title>"
   ```
   *(Or `--update <DOC_ID>` if updating an existing doc.)*
2. If `gdocs` prompts for write permission (`gdocs.write`), request it via `ask_custom_permission` as instructed in the `gdocs` skill.
3. Verify the document URL:
   ```powershell
   gdocs readonly get-url <DOC_ID>
   ```
4. Return to the user:
   - The clickable **Google Docs link**
   - A concise bilingual summary of key decisions and action items
   - Any `[待确认 / Cần xác nhận]` items that need human review.
