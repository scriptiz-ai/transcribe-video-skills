# OpenAI Whisper API (`whisper-1`)

Timed transcription over HTTPS using the **Audio transcriptions** endpoint. Use after extracting audio from a video (e.g. ffmpeg or yt-dlp) into a supported format.

## Credential

- `**OPENAI_API_KEY`** — API key from the OpenAI dashboard (Bearer token).
- Export in the shell before calling `curl` or your script: `export OPENAI_API_KEY="sk-..."`.
- Never commit keys or echo them into logs or transcript JSON artifacts.

## Endpoint

- **URL:** `POST https://api.openai.com/v1/audio/transcriptions`
- **Auth:** `Authorization: Bearer <OPENAI_API_KEY>`
- **Body:** `multipart/form-data`

## Request fields (typical)


| Field             | Value          | Notes                                                                                                                                          |
| ----------------- | -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| `file`            | Audio file     | Supported types include flac, mp3, mp4, mpeg, mpga, m4a, ogg, wav, webm (see current OpenAI docs for limits).                                  |
| `model`           | `whisper-1`    | Transcription model.                                                                                                                           |
| `language`        | ISO-639-1 code | e.g. `ko`, `en`. Improves accuracy when set correctly.                                                                                         |
| `response_format` | `verbose_json` | Returns segment-level timestamps (`segments[].start`, `segments[].end` in **seconds**). Use this when building timed transcript JSON segments. |


Other `response_format` values (`json`, `text`, `srt`, `vtt`, etc.) exist; use `**verbose_json`** when you need start/end times per segment.

Optional env tuning (if your runner supports them):

- `**STT_MAX_AUDIO_BYTES`** — reject uploads above this size (many stacks default ~25 MiB).
- `**STT_TIMEOUT_MS`** — HTTP client timeout (long audio can need several minutes).

## Example (`curl`)

Assume `audio.m4a` is already on disk.

```bash
export OPENAI_API_KEY="sk-..."   # set securely; do not paste into transcripts

curl -sS "https://api.openai.com/v1/audio/transcriptions" \
  -H "Authorization: Bearer ${OPENAI_API_KEY}" \
  -F "file=@audio.m4a" \
  -F "model=whisper-1" \
  -F "response_format=verbose_json" \
  -F "language=ko"
```

## Response shape (`verbose_json`)

Illustrative fields (see OpenAI docs for the full schema):

```json
{
  "text": "full transcript ...",
  "duration": 123.45,
  "segments": [
    { "id": 0, "start": 0.0, "end": 2.5, "text": "Hello" }
  ]
}
```

- `**segments[].start` / `segments[].end**` — seconds (float).
- Map to transcript JSON **milliseconds**: `startMs = Math.round(start * 1000)`, `endMs = Math.round(end * 1000)`.
- If `segments` is empty but `text` is present, treat as a single segment or split per your policy.

## Errors

- Non-2xx responses include a JSON body with an `error` object; read `error.message` for debugging (without leaking keys).
- **413 / size errors:** shorten audio, re-encode to a smaller bitrate, or raise limits only within provider constraints.

## Official docs

- [https://platform.openai.com/docs/guides/speech-to-text](https://platform.openai.com/docs/guides/speech-to-text)  
- [https://platform.openai.com/docs/api-reference/audio/createTranscription](https://platform.openai.com/docs/api-reference/audio/createTranscription)

