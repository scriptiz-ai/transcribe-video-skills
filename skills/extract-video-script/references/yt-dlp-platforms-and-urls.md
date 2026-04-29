# yt-dlp: Supported platforms and URL shapes

**yt-dlp is not a YouTube-only tool.** It ships many per-site extractors; as long as the video or stream URL is correct, metadata, captions, and audio extraction can be aligned to the same transcript JSON interchange model (written under `.scriptiz/transcripts/` per the skill).

## Official lists

- Current **full supported-site index**: [https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md](https://github.com/yt-dlp/yt-dlp/blob/master/supportedsites.md)
- Extractors are added, changed, or **marked broken** across versions. If something fails, prefer `yt-dlp -U` and retry.

## Common examples (single-video links)

Typical **single-video** URL patterns below. If you only pass a channel home or search results page, yt-dlp may treat it as a tab or list, not one clip.


| Kind                     | Example of a correct shape                                      | Notes                                                                  |
| ------------------------ | --------------------------------------------------------------- | ---------------------------------------------------------------------- |
| **YouTube (standard)**   | `https://www.youtube.com/watch?v=VIDEO_ID`                      | 11-character id after `v=`                                             |
| **YouTube Shorts**       | `https://www.youtube.com/shorts/VIDEO_ID`                       | Often same extractor family as long-form                               |
| **youtu.be**             | `https://youtu.be/VIDEO_ID`                                     | Short share link                                                       |
| **YouTube Music / tabs** | Site-specific URLs                                              | See `youtube:` variants in supportedsites                              |
| **TikTok**               | e.g. `https://www.tiktok.com/@user/video/123…`                  | Short links like `vm.tiktok.com` often have extractors too             |
| **Instagram**            | Reels / post **permalinks** (address bar when the clip is open) | Stories, private content, or login-only items may fail or need cookies |
| **X (Twitter)**          | The tweet URL for a tweet that has a video attached             | Video-tweet permalink                                                  |
| **Vimeo, etc.**          | The service’s **single-video** page URL                         | Path shape differs per site                                            |


**Rule of thumb:** prefer an official web **permalink that points at one clip.**

## When a link looks wrong

1. **Missing scheme**
  - If you only have `youtube.com/...`, prepend `https://` → `https://youtube.com/...`
2. **Channel, playlist, or search only**
  - e.g. `youtube.com/@channel` or `.../playlist?list=...` only → you need a **specific** watch, Shorts, or youtu.be link for one video.
3. **Truncated share text or line breaks**
  - Messenger-clipped strings or broken `watch?v=` → ask the user for the **full address-bar URL**.
4. **App-only deep links**
  - If you can convert `instagram://` (and similar) to a web URL, use the browser permalink instead.
5. **Geo, age, or login gates**
  - The site may be supported but access can still block captions and STT. Use `YTDLP_PROXY`, cookies (`--cookies-from-browser`, etc.) per platform policy and yt-dlp docs.
6. **Unsupported URL**
  - Unsupported in yt-dlp errors often means wrong shape, unsupported host, or dead link. Fix toward the table patterns above and retry.

## Quick URL validity check

Validate the extractor without a full download:

```bash
yt-dlp --simulate --no-download -j "https://..." > /dev/null
```

Or metadata only:

```bash
yt-dlp -J "https://..." | head -c 2000
```

If JSON appears with `title`, `id`, etc., you usually have a single recognized resource.

## Transcript JSON `platform` field in this skill

- Do not hard-code `"youtube"` for every host; map from yt-dlp metadata (extractor key or hostname) to values like `"tiktok"`, `"instagram"`, etc., to keep coverage honest.
- **In short:** set `platform` to whatever source the tool recognized for that **single** video.

