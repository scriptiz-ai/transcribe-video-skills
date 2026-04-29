---
name: extract-video-script
description: >
  Extract timed transcripts from video URLs using yt-dlp, ffmpeg, and optional cloud STT.
  Use whenever the user wants captions/subtitles from video links—YouTube (including Shorts), TikTok, Instagram,
  and many other yt-dlp-supported sites—or STT fallback (Whisper or xAI), proxy-based downloads, timed transcript JSON,
  fixing broken/wrong URL formats—CLI-first “transcript from this link”
  flows even without naming a specific product.
---

# extract-video-script

This skill defines **shell-based** transcript extraction: environment variables, **fallback order**, and a **single canonical JSON file per video** under `.scriptiz`. No MCP or Docker is required. It does **not** depend on any particular host app, marketplace, or packaging format—only on being able to run the documented CLI steps and write files in the workspace.

**Platforms:** yt-dlp supports **many hosts**, not only YouTube—e.g. **Shorts**, **TikTok**, **Instagram** reels/posts (when the extractor works), **X/Twitter** video posts, **Vimeo**, and hundreds more listed upstream. See `references/yt-dlp-platforms-and-urls.md` for typical URL shapes and how to fix bad links.

## Artifact layout (`.scriptiz`)

All **final transcript artifacts** for this skill live under the workspace (project root):

- **Directory:** `.scriptiz/transcripts/` (create it if missing).
- **One video → one file:** exactly **one** UTF-8 JSON document per file (pretty-print or minified—both valid). Do **not** put multiple unrelated videos in one file.
- **Composite filename:** `{platformSlug}__{videoIdSlug}.json`
  - Derive `platformSlug` and `videoIdSlug` from the transcript JSON’s `platform` and `videoId` after normalization:
    - Lowercase `platform`; map to a short slug (e.g. `youtube`, `tiktok`, `instagram`, `twitter`).
    - For both slug parts: replace any run of characters outside `[a-z0-9]` with a single `_`, trim leading/trailing `_`, and collapse duplicate underscores.
  - Examples: `youtube__dQw4w9WgXcQ.json`, `tiktok__7123456789012345678.json`.
- **Optional raw dumps:** yt-dlp subtitles, audio, or temp files may live under `.scriptiz/raw/{platformSlug}__{videoIdSlug}/` (or system temp) so `**.scriptiz/transcripts/` stays only canonical JSON**.

After writing, tell the user the **absolute or workspace-relative path** to the transcript file.

## Prerequisites and installs

Before running commands, verify binaries exist. If anything is missing, install first and confirm versions.

### yt-dlp

1. Check: `command -v yt-dlp` or `yt-dlp --version`.
2. If missing:
  - **macOS (Homebrew):** `brew install yt-dlp`
  - **pip / pipx:** `pipx install yt-dlp` or `python3 -m pip install --user yt-dlp`
  - **Official binaries:** follow current instructions at `https://github.com/yt-dlp/yt-dlp#installation`

Ensure `yt-dlp` is on `PATH` in the same environment the agent uses.

### ffmpeg

Required when extracting audio for STT or when yt-dlp invokes ffmpeg for mux/postprocess.

1. Check: `command -v ffmpeg` and `ffmpeg -version`.
2. If missing:
  - **macOS:** `brew install ffmpeg`
  - **Debian/Ubuntu:** `sudo apt install ffmpeg`

### Optional: API keys for STT fallback

When captions are unavailable, Whisper-class or xAI STT needs credentials. Set **environment variables** in the agent or user shell (never paste keys into transcript JSON or logs).


| Purpose                                 | Typical env var  | Notes                                                                                            |
| --------------------------------------- | ---------------- | ------------------------------------------------------------------------------------------------ |
| OpenAI Whisper (`audio/transcriptions`) | `OPENAI_API_KEY` | Bearer token for `https://api.openai.com`. Export before calling curl/scripts that upload audio. |
| xAI STT                                 | `XAI_API_KEY`    | Bearer token for `https://api.x.ai/v1/stt`.                                                      |


Step-by-step HTTP usage (request shape, `curl`, response mapping):

- **OpenAI Whisper:** `references/openai-whisper-api.md`
- **xAI STT:** `references/xai-stt-api.md`

Optional tuning used by many implementations (export if needed):

- `STT_MAX_AUDIO_BYTES` — max audio file size for upload (default often ~25 MiB).
- `STT_TIMEOUT_MS` — HTTP timeout for STT requests.

Example (interactive shell):

```bash
export OPENAI_API_KEY="sk-..."   # use your provider dashboard to create and rotate keys
export XAI_API_KEY="xai-..."      # only if using xAI STT
```

For **CI or IDE**, configure the same variables in the environment panel or a local `.env` loaded by your runner—**do not commit** key files.

## Agent workflow

1. Normalize and validate the URL (scheme, single-video permalink—not only channel/search pages). If extraction fails, use `**references/yt-dlp-platforms-and-urls.md`** to infer the correct format. Assume **YouTube** only when the host clearly indicates it.
2. Run **yt-dlp** for metadata and subtitles; avoid full video download when only subs are needed.
3. If captions are missing or unusable, extract audio (often via yt-dlp + ffmpeg) and run **STT** following [Fallback chain](#fallback-chain).
4. Build **one JSON object** matching [Transcript record (JSON)](#transcript-record-json) and write it to `**.scriptiz/transcripts/{platformSlug}__{videoIdSlug}.json`** (see [Artifact layout](#artifact-layout-scriptiz)).

## Fallback chain

Apply **in order** until you have usable segments:

1. **Manual / uploaded captions** (yt-dlp subtitle tracks).
2. **Auto-generated captions** if the platform provides them for the target language.
3. **Whisper-class STT** (e.g. OpenAI `whisper-1` transcription API) on extracted audio—requires `OPENAI_API_KEY` (or your stack’s equivalent).
4. **xAI STT** when configured—requires `XAI_API_KEY`.

Record which path produced the final text using `sttProvider` in the JSON object: `"native"`, `"whisper"`, or `"xai"`. Prefer manual captions over auto when both exist.

## Proxy (`YTDLP_PROXY`)

For corporate or geo egress:

- Set `**YTDLP_PROXY`** (or system `HTTPS_PROXY` / `ALL_PROXY` per policy) so **yt-dlp** uses the proxy consistently.
- Apply the same proxy to any HTTP client that downloads audio for STT if traffic must leave through the same egress.
- Never print proxy URLs containing embedded passwords into transcripts or JSON files.

## yt-dlp usage notes

- Pin intent: formats, subtitle languages, `--skip-download` when only subtitles are needed.
- **Multi-site:** subtitle/caption availability differs by platform; always list tracks (`--list-subs`) when unsure.
- **YouTube (and Shorts):** request target language subtitles; add auto-subs only when manual tracks may be absent. Shorts URLs use `youtube.com/shorts/VIDEO_ID` (same 11-char id as watch URLs).
- **Metadata:** `-J` / `--print` so `videoId`, `title`, `channel`, duration map cleanly into the transcript JSON; set JSON `platform` from extractor id / hostname, not always `"youtube"`.
- Validate URLs before heavy work: `yt-dlp --simulate --no-download -j "<url>"` (see `references/yt-dlp-platforms-and-urls.md`).
- Keep platform-specific flags documented beside commands; the **transcript JSON shape stays one interface** across hosts.

## FFmpeg usage notes

Use ffmpeg when:

- Audio must be exported for STT (e.g. wav/mp3 pipeline).
- Segment timestamps need adjustment after STT.

Prefer yt-dlp’s built-in ffmpeg integration when it reduces steps; call ffmpeg explicitly when you need a fixed format for STT upload.

## Transcript record (JSON)

The file contains **one** root object with this shape:

```json
{
  "videoId": "abc123",
  "platform": "youtube",
  "title": "...",
  "channel": "...",
  "durationMs": 3600000,
  "sttProvider": "native",
  "segments": [{ "text": "...", "startMs": 0, "endMs": 5000, "lang": "ko" }]
}
```


| Field         | Meaning                                                                                                           |
| ------------- | ----------------------------------------------------------------------------------------------------------------- |
| `videoId`     | Stable ID on that platform (e.g. YouTube’s 11-char id; other sites use their own ids from yt-dlp metadata).       |
| `platform`    | Host/extractor identity, e.g. `"youtube"`, `"TikTok"`, `"instagram"`—match what yt-dlp reports, not YouTube-only. |
| `durationMs`  | Duration in milliseconds when known.                                                                              |
| `sttProvider` | `"native"`                                                                                                        |
| `segments`    | Ordered cues; use per-segment `lang` for mixed-language content, else set top-level `language`.                   |


For strict **field names** (e.g. segment `index`, transcript `source` enums) when exchanging data with typed validators, see `references/schema-reference.md`. Examples: `references/transcript-example-native.json`, `references/transcript-example-stt.json`. Multi-platform URLs and fixing bad links: `references/yt-dlp-platforms-and-urls.md`. Whisper vs xAI HTTP details: `references/openai-whisper-api.md`, `references/xai-stt-api.md`.

To **load, validate, or summarize an existing file** under `.scriptiz/transcripts/` without re-extracting, use the companion skill `**read-video-transcript`**.

## Tool-calling shape (for prompts)

Expose three conceptual tools for agent prompts:

1. `**extract_metadata`** — URL in → metadata + candidate subtitle languages.
2. `**fetch_transcript_native`** — captions via yt-dlp first; empty if none usable.
3. `**transcribe_audio`** — audio path + provider → segments (credentials via env as above).

Arguments and results should stay JSON-friendly (strings, numbers, arrays of segments).

## Scope

Focus on **single-resource transcript extraction** from a URL. Bulk playlist/channel ingestion or unrelated UI/list features are out of scope unless the user explicitly asks.