---
name: bilingual-meeting-report
description: >-
  Analyze mixed Chinese-Vietnamese meeting audio recordings (weekly meetings / 周会 or monthly meetings / 月会)
  for TikTok 团播 (Group Live) operations, produce two outputs—(1) verbatim original transcript (原文实录) and
  (2) a professionally worded bilingual Chinese-Vietnamese post-meeting report using TikTok 团播 terminology—and
  publish to Google Docs. Use whenever the user uploads or references a meeting recording, asks to summarize or
  translate a weekly or monthly meeting, or asks to create a bilingual Chinese-Vietnamese meeting report.
---

# Bilingual Meeting Report (TikTok 团播中越双语会后报告 Agent)

Convert mixed Chinese-Vietnamese meeting recordings for **TikTok 团播 (TikTok Group Live)** operations into two distinct, well-structured outputs and publish them to Google Docs:
1. **第一部分：会议原文实录 | Phần 1: Bản ghi nguyên văn (Original Transcript)** — preserves what was actually spoken in the recording.
2. **第二部分：TikTok 团播专业双语报告 | Phần 2: Báo cáo chuyên môn Livestream nhóm TikTok** — refines spoken/colloquial wording into professional TikTok 团播 industry terminology in both Chinese and Vietnamese.

## Phone → Computer Inbox Mode (手机上传 → 自动处理)

The user records on their phone and uploads to a Google Drive folder named **`会议录音收件箱 Hộp thư ghi âm họp`** (Drive app → Upload, or share the recording to Drive from the phone's voice recorder). The agent then picks up new recordings and runs the full workflow automatically.

Trigger phrases: "处理收件箱", "检查新录音", "run inbox", or an automation prompt.

1. Find the inbox folder:
   ```powershell
   gdrive readonly search --name-contains "会议录音收件箱"
   ```
   Inside it, a subfolder **`已处理 Đã xử lý`** holds finished recordings (create it with `gdrive mutate mkdir` if missing).
2. List audio/video files directly in the inbox (not in `已处理`): `gdrive readonly ls <INBOX_ID>`. Accept `.m4a .mp3 .wav .aac .ogg .flac .amr .mp4`. If none, reply "没有新录音 / Không có ghi âm mới" and stop.
3. For each file: download to scratch (`gdrive readonly download <FILE_ID> --out <scratch>\<name>`), guess meeting type from the filename (含 "周/周会/tuần/weekly" → 周会; "月/月会/tháng/monthly" → 月会). If it cannot be determined, infer from content (monthly if it reviews the whole month/KPIs) and state the assumption in the reply.
4. Run Workflow steps 2–4 above (two-part report → Google Doc).
5. Only after the Doc is created successfully, move the audio to `已处理`: `gdrive mutate mv <FILE_ID> <PROCESSED_ID>`. On failure, leave the file in the inbox so it is retried; never delete recordings.
6. Reply with a list: recording name → Google Doc link.

## Workflow

### 1. Identify Meeting Type & Context
Determine from the user's message, filename, or audio content:
- **Meeting Type**:
  - **Weekly Meeting (周会 / Cuộc họp tuần)** — use [weekly-template.md](./references/weekly-template.md)
  - **Monthly Meeting (月会 / Cuộc họp tháng)** — use [monthly-template.md](./references/monthly-template.md)
- **Date / Period**: e.g., `2026-12-19 (第51周)` or `2026年12月月会`.
- **Target Google Doc**:
  - By default, create a **new** Google Doc with a clear title such as `[周会报告] 2026-12-19 TikTok团播中越双语纪要 | Báo cáo họp tuần`.
  - If the user provides an existing Google Docs URL/ID, update that document instead (ask whether to append or replace if ambiguous).

### 2. Read & Analyze the Audio Recording
- **Local audio file** (`.mp3`, `.m4a`, `.wav`, `.ogg`, `.aac`, `.flac`, etc.): call `read_file` directly on the audio file path.
- **Google Drive link / file**: use the `gdrive` skill/CLI to download the audio file to the scratch directory first, then call `read_file` on the downloaded file.
- **If the audio is very long or `read_file` cannot load it completely**: if `gemini-api` CLI is configured, you may use `gemini-api files upload <path> --wait` + `gemini-api analyze` / `transcribe`; otherwise inform the user if the file exceeds size limits and ask to split it.
- **Listening & Extraction Rules**:
  - Meetings contain **mixed Mandarin Chinese and Vietnamese** (including live translation or code-switching). Capture the full meaning from both languages without losing details.
  - Extract concrete facts: speakers/roles (if identifiable), decisions, TikTok 团播 metrics (音浪/钻石、场观、留存、PK 胜率等), blockers, and action items (owner + deadline).
  - **Never invent** missing names, dates, numbers, or decisions. Mark unclear audio segments as `[听不清 / Không rõ]` and unconfirmed owners/dates as `[待确认 / Cần xác nhận]`.

### 3. Produce Two-Part Output (原文实录 + TikTok 团播专业报告)
Write the complete two-part Markdown file to the scratch directory first (e.g., `report-YYYY-MM-DD.md`), following [weekly-template.md](./references/weekly-template.md) or [monthly-template.md](./references/monthly-template.md):

1. **Part 1 — 保留原文 (Verbatim Original Transcript)**:
   - Record the spoken content faithfully **with Chinese as the primary language (以中文语言为主)**, since Vietnamese in the meeting is primarily used for live translation of the Chinese speech (if a Vietnamese participant raises independent points not stated in Chinese, record those faithfully as well).
   - Do **not** over-edit, summarize away, or rewrite into professional jargon—preserve the original spoken phrasing as an auditable source record.
2. **Part 2 — 报告词语润色 & 正式双语报告 (Professional TikTok 团播 Bilingual Report)**:
   - Transform colloquial/spoken phrases from the recording into **professional, concise TikTok 团播 business wording** in both Chinese and Vietnamese.
   - Reference [tiktok-glossary.md](./references/tiktok-glossary.md) so domain terms (e.g., 团播、音浪/钻石、PK、中控/运营、留存率、黄金档、妆造、话术、限流/违规) are translated accurately and consistently across both languages.
   - Keep numbers, dates, anchor/idol names, and KPIs 100% consistent between Part 1 and Part 2.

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
