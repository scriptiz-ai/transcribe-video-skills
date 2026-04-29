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

## OpenAI Codex (plugin)

This repo includes a **Codex** manifest at [`.codex-plugin/plugin.json`](.codex-plugin/plugin.json) and a **repo-scoped marketplace** at [`.agents/plugins/marketplace.json`](.agents/plugins/marketplace.json) (display name **Scriptiz AI** → plugin **transcribe-video**, source is this repo root).

After cloning or pulling the repo, restart Codex and open the plugin directory: choose marketplace **Scriptiz AI**, then install **transcribe-video**.

Add or refresh the marketplace from the CLI (see [Codex plugin build](https://developers.openai.com/codex/plugins/build)):

```bash
codex plugin marketplace add scriptiz-ai/transcribe-video-skills
# or pin a branch:
codex plugin marketplace add scriptiz-ai/transcribe-video-skills --ref main
```

Then enable **transcribe-video** in Codex settings / plugin list.

If the marketplace tab is empty after refresh, Codex may be skipping `local` paths inside a Git checkout. This repo uses a **`url` plugin source** pointing at the same GitHub repo so entries resolve correctly. Run:

```bash
codex plugin marketplace upgrade scriptiz-ai
```

Then restart Codex / the plugin UI.

## Claude Code (plugin + marketplace)

This repo is a **single plugin** whose root contains [`.claude-plugin/plugin.json`](.claude-plugin/plugin.json) (Claude Code), [`.codex-plugin/plugin.json`](.codex-plugin/plugin.json) (OpenAI Codex), and [`skills/`](skills/).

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
