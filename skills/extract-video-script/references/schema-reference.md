# Schema alignment (optional)

If your stack uses typed validators for transcripts, a common strict shape uses **segments** with `index`, `startMs`, `endMs`, `text`, and a transcript-level `source`: `native_caption` \| `auto_caption` \| `stt`.

The **transcript JSON** in this skill uses a slightly flatter, file-oriented interchange shape (`videoId`, `sttProvider`, etc.). When importing into strict stores, map:

- Transcript JSON `sttProvider` `"native"` → combine with caption kind to match `native_caption` vs `auto_caption`.
- Transcript JSON `sttProvider` `"whisper"` \| `"xai"` → `source: "stt"` with provider tracked in your own metadata if needed.

