# transcribe-video-skills

**Repository:** [github.com/scriptiz-ai/transcribe-video-skills](https://github.com/scriptiz-ai/transcribe-video-skills) · `git@github.com:scriptiz-ai/transcribe-video-skills.git`

Claude / agent skills for **extracting** and **reading** video transcripts: yt-dlp, ffmpeg, optional Whisper / xAI STT, and canonical JSON under `.scriptiz/transcripts/`.

## Skills in this repo


| Skill                                                          | Purpose                                                                   |
| -------------------------------------------------------------- | ------------------------------------------------------------------------- |
| [extract-video-script](skills/extract-video-script/SKILL.md)   | Extract timed transcripts from video URLs; write one JSON file per video. |
| [read-video-transcript](skills/read-video-transcript/SKILL.md) | Load, validate, and use saved transcript JSON (no re-download).           |


## Install ([skills.sh](https://skills.sh) / `npx skills`)

Install from **GitHub** (`https://github.com/scriptiz-ai/transcribe-video-skills.git`):

```bash
npx skills add scriptiz-ai/transcribe-video-skills -g -y
```

Or with the full clone URL:

```bash
npx skills add https://github.com/scriptiz-ai/transcribe-video-skills.git -g -y
```

Install **specific** skills only:

```bash
npx skills add scriptiz-ai/transcribe-video-skills --skill extract-video-script --skill read-video-transcript -g -a claude-code -y
```

Point to a **subpath** (same layout works):

```bash
npx skills add https://github.com/scriptiz-ai/transcribe-video-skills/tree/main/skills/extract-video-script
```

Discoverable layout: skills live under `./skills/*/SKILL.md`; see [vercel-labs/skills](https://github.com/vercel-labs/skills) CLI docs.

## Claude Code plugin manifest

`[.claude-plugin/plugin.json](.claude-plugin/plugin.json)` describes the marketplace-style package metadata (`transcribe-video`).

## develop

- Local eval workspace (`extract-video-script-workspace/`) is **gitignored** by default. Re-run your eval pipeline or clone artifacts separately if you need them in-repo.

## License

MIT# transcribe-video-skills
