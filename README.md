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

## Claude Code (plugin + marketplace)

This repo is a **single plugin** whose root contains [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json) and [`skills/`](skills/).

Optional **marketplace catalog** for teams: [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json) (`scriptiz-ai` marketplace → `transcribe-video` plugin).

Add the marketplace from a Git checkout URL, then install the plugin (namespaced skills, e.g. `/transcribe-video:extract-video-script`):

```bash
claude plugin marketplace add https://github.com/scriptiz-ai/transcribe-video-skills
claude plugin install transcribe-video@scriptiz-ai
```

Or from **Claude Code** slash commands: `/plugin marketplace add …` then `/plugin install transcribe-video@scriptiz-ai`.

Validate the manifest locally:

```bash
claude plugin validate /path/to/transcribe-video-skills
```

See [Create plugins](https://code.claude.com/docs/en/plugins) and [Plugin marketplaces](https://code.claude.com/docs/en/plugin-marketplaces).

## develop

- Local eval workspace (`extract-video-script-workspace/`) is **gitignored** by default. Re-run your eval pipeline or clone artifacts separately if you need them in-repo.

## License

MIT
