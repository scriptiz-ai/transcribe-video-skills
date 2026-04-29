---
name: read-video-transcript
description: >
  Read, validate, and use saved video transcript JSON (timed segments) from disk—especially under
  `.scriptiz/transcripts/{platformSlug}__{videoIdSlug}.json` from extract-video-script. Use whenever the user
  wants to open, parse, summarize, search, quote, or programmatically consume an existing transcript file without
  re-fetching the video; also when they mention "read the transcript JSON", "load scriptiz transcript",
  "segments from the saved file", or "what did we already extract for this video id".
---

# read-video-transcript

Companion to **`extract-video-script`**. This skill is **read-only**: load UTF-8 JSON from the workspace, parse it with a JSON library or `jq`, and reason over the **segments** list. It does **not** call yt-dlp, STT, or rewrite canonical transcript files unless the user explicitly asks you to fix or migrate data.

## Where files live

Default layout (same as extract-video-script):

- **Directory:** `<project-root>/.scriptiz/transcripts/`
- **Filename pattern:** `{platformSlug}__{videoIdSlug}.json` (one root JSON object per file, **not** NDJSON)

If the user passes an **absolute or relative path**, read that file first. If they only give **`platform` + `videoId`**, build the same composite basename (slug rules: lowercase platform, `[a-z0-9]` only per slug part with runs of other chars → `_`, trim/collapse `_`) and look under `.scriptiz/transcripts/`. If unsure which file, list the directory and match by substring or `videoId`.

## Parsing

1. Read the file as **UTF-8** (strip a leading BOM if present).
2. Parse exactly **one** JSON value: `json.loads` / `JSON.parse` → must be a **single object** `{ ... }`, not an array at the root and not newline-delimited records.
3. If parsing fails, report the error and line/offset if your tool provides it—do not invent segments.

## Expected fields (flexible)

**Core** (present in the skill’s canonical shape; treat missing keys as a warning or ask the user if the task needs them):

| Field | Role |
| --- | --- |
| `videoId` | Stable id on that host. |
| `platform` | Host / extractor name (e.g. `youtube`). |
| `title` | Human title when known. |
| `channel` | Channel or uploader string when known. |
| `durationMs` | Length in ms when known (may be omitted in some pipelines). |
| `sttProvider` | Source of the text: e.g. `native`, `whisper`, `xai`, or producer-specific values like `native_caption` from strict/interchange mappings. |
| `segments` | Array of cues; each cue should have at least `text`, `startMs`, `endMs` (numbers in milliseconds). |

**Common optional** fields you may see in real files: `sourceUrl`, `language`, `captionKind`, `extractedAt`, per-segment `lang`. Do not fail the whole read solely because extras exist.

For interchange vs strict typing (e.g. `native_caption` / `auto_caption`), see `extract-video-script/references/schema-reference.md`.

## Sanity checks (after parse)

Use these when validating or before downstream export:

- `segments` is an array; if empty, say so clearly.
- For each segment: numeric `startMs` and `endMs`, `startMs <= endMs` (flag violations if not).
- Optional: segments are roughly **time-ordered**; if not, mention it when timing matters.

## What to return to the user

Depends on the ask:

- **Q&A / summary:** use `title`, `platform`, `videoId`, and joined segment `text` (respect order).
- **Quotes / citations:** include `startMs`–`endMs` (or convert to `mm:ss` for readability).
- **Search:** scan `segment.text` (case policy per user).
- **Tool/json output:** return a small object with metadata fields plus `segments` or a slice, not the whole file if it is huge—truncation should be explicit.

## Shell snippets

Pretty-print and spot-check keys:

```bash
python3 -c "import json,sys; p=sys.argv[1]; d=json.load(open(p,encoding='utf-8')); print(sorted(d.keys())); print(len(d.get('segments')or[]))" path/to/youtube__VID.json
```

```bash
jq 'keys, (.segments | length)' path/to/youtube__VID.json
```

List saved transcripts in a project:

```bash
ls -1 .scriptiz/transcripts/*.json 2>/dev/null || true
```

## Scope

- **In scope:** reading, validating, summarizing, reformatting output **from** loaded JSON, suggesting fixes when data is inconsistent.
- **Out of scope:** downloading video, running STT, or writing a **new** canonical transcript unless the user explicitly requests a new extraction (then use **`extract-video-script`**).

See also: **`extract-video-script`** ([Transcript record (JSON)](../extract-video-script/SKILL.md#transcript-record-json)).
