# xAI speech-to-text (`POST /v1/stt`)

Timed transcription using xAI’s STT HTTP API. Use after audio is extracted from a video into a file suitable for upload.

## Credential

- `**XAI_API_KEY**` — API key from the xAI developer console (Bearer token).
- Export before calling: `export XAI_API_KEY="xai-..."`.
- Never commit keys or paste them into logs or transcript JSON artifacts.

## Endpoint

- **URL:** `POST https://api.x.ai/v1/stt`
- **Auth:** `Authorization: Bearer <XAI_API_KEY>`
- **Body:** `multipart/form-data`

## Request fields (typical)

Multipart parts:


| Field      | Notes                                                                                                                     |
| ---------- | ------------------------------------------------------------------------------------------------------------------------- |
| `format`   | Often set to `true` so responses include formatting / ITN behavior appropriate for the pipeline (match current xAI docs). |
| `language` | Language code for the utterance (used with formatting when enabled).                                                      |
| `file`     | Audio file field — **must be the last part** in the multipart body (some clients require explicit ordering).              |


Implementations that mirror production stacks append `**file` last** after `format` and `language`.

Optional tuning:

- `**STT_MAX_AUDIO_BYTES`** — max upload size (defaults around tens of MiB in many runners).
- `**STT_TIMEOUT_MS`** — HTTP timeout for long files.

## Example (`curl`)

Field order matches “metadata first, file last”:

```bash
export XAI_API_KEY="xai-..."   # set securely

curl -sS "https://api.x.ai/v1/stt" \
  -H "Authorization: Bearer ${XAI_API_KEY}" \
  -F "format=true" \
  -F "language=ko" \
  -F "file=@audio.m4a"
```

Use `@path` so curl streams the file correctly.

## Response shape (illustrative)

Parsed JSON often includes:

```json
{
  "text": "full transcript ...",
  "duration": 12.34,
  "words": [
    { "text": "hello", "start": 0.1, "end": 0.4 }
  ]
}
```

- If `**words**` is present, each item may carry `**start` / `end` in seconds**. Map to transcript JSON segments: `startMs` / `endMs` via `Math.round(seconds * 1000)`, one segment per word or merge adjacent words into larger segments per product rules.
- If only `**text`** (and optionally `**duration`**) is present, synthesize a single segment or chunk by duration as needed.

Exact fields follow xAI’s current API; validate against their documentation when upgrading integrations.

## Errors

- Non-2xx: read response body for codes and messages; do not print bearer tokens in error dumps.

## Official docs

- [https://docs.x.ai/docs/guides/audio](https://docs.x.ai/docs/guides/audio)  
- Model / capability overview (including speech-to-text): [https://docs.x.ai/developers/model-capabilities/audio/speech-to-text](https://docs.x.ai/developers/model-capabilities/audio/speech-to-text)

