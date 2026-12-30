# soclip

**TikTok / YouTube / Instagram / X / Facebook video download API — as a CLI.**

Give it a social video URL, get direct media links and metadata back. No yt-dlp to host, no proxies, no scraping stack.

[Website](https://soclip.dev) · [Docs](https://soclip.dev/docs) · [Guides](https://soclip.dev/guides) · [Pricing](https://soclip.dev/pricing) · [Get 500 free credits](https://soclip.dev) · [npm](https://www.npmjs.com/package/soclip-cli)

[![npm](https://img.shields.io/npm/v/soclip-cli.svg)](https://www.npmjs.com/package/soclip-cli)
[![license](https://img.shields.io/npm/l/soclip-cli.svg)](./LICENSE)
[![node](https://img.shields.io/node/v/soclip-cli.svg)](https://www.npmjs.com/package/soclip-cli)

```bash
npm i -g soclip-cli
soclip config set-key <your-api-key>          # key from https://soclip.dev
soclip "https://www.tiktok.com/@user/video/…" --quality best
```

Package name is `soclip-cli`. The command it installs is `soclip`.
Machine-readable docs for agents: <https://soclip.dev/llms.txt>

## Why not yt-dlp

yt-dlp is excellent on a laptop. In a worker, a bot, or an MCP tool it means maintaining extractors, IP rotation, and breakage. soclip is the same job as an HTTP API: URL in, JSON + direct links out. `$0.002` per call, 500 free credits, credits never expire.

## Setup API Key

Get your API key at [https://soclip.dev](https://soclip.dev) (Google or GitHub login — 500 free credits on signup), then save it:

```bash
soclip config set-key <your-api-key>
```

This writes to `~/.soclip/config.json`.

Alternatively, set the `SOCLIP_API_KEY` environment variable:

```bash
export SOCLIP_API_KEY="your-api-key"
```

### Key resolution order

The CLI uses the first key it finds:

1. **`SOCLIP_API_KEY` environment variable** — highest priority, overrides the config file
2. `~/.soclip/config.json`

Handy for CI or for running one command against a different account without
touching your saved config.

## Usage & Examples

### 1. Extract Video Summary & Available Qualities

```bash
soclip "https://www.tiktok.com/@tiktok/video/7106594312292453675"
```

**Output:**
```text
Title:     how many frogs did you find? 🐸
Source:    tiktok
Duration:  15s
Thumbnail: https://p16-common-sign.tiktokcdn-us.com/...

Qualities (3):
  - HD
  - SD
  - Audio

Use --quality best|worst|hd|sd|audio to get a direct link, or --json for the full response.
```

### 2. Output Direct Video Link (`--quality`)

```bash
soclip "https://www.tiktok.com/@tiktok/video/7106594312292453675" --quality best
```

**Output:**
```text
https://api.soclip.dev/v1/dl?url=...&q=hd
```

Accepted values:

| Value      | Meaning                             |
| ---------- | ----------------------------------- |
| `best`     | The HD video (first entry)          |
| `worst`    | The lowest video version (SD if any)|
| `hd` / `sd` / `audio` | That exact entry          |

### 2b. Download the file

Direct links redirect to a CDN and the signed URL carries no usable filename, so
follow redirects with `-L` and name the output explicitly with `-o`:

```bash
curl -L -o video.mp4 "$(soclip "<url>" --quality best)"
```

> Do **not** use `curl -O` here. Without `-L` it saves a 0-byte file (it stores
> the redirect, not the video), and `-O` cannot derive a filename from a signed
> CDN URL.

### 3. Check Account Balance

```bash
soclip balance
```

**Output:**
```text
Balance: 100 credits
```

### Optional: Full JSON Output

```bash
soclip "https://www.tiktok.com/@tiktok/video/7106594312292453675" --json
```

## Supported Platforms

| Platform | Supported Content | Output | API Page |
| --- | --- | --- | --- |
| **TikTok** | Videos, Photo Slides | Watermark-free HD/SD MP4 + MP3 audio | [TikTok API](https://soclip.dev/api/tiktok-video-download-api) |
| **YouTube** | Videos & Shorts | Up to 1080p MP4 + MP3 audio (valid ~1h) | [YouTube API](https://soclip.dev/api/youtube-video-download-api) |
| **Instagram** | Public Reels, Posts, Carousels, `/share/` | HD/SD MP4 & original carousel images | [Instagram API](https://soclip.dev/api/instagram-video-download-api) |
| **X (Twitter)** | Video & GIF tweets (`x.com` / `twitter.com`) | HD/SD MP4 + tweet text & `@handle` | [Twitter (X) API](https://soclip.dev/api/twitter-video-download-api) |
| **Facebook** | Public Reels, Videos, `fb.watch`, `/share/` | Downloadable HD/SD MP4 | [Facebook API](https://soclip.dev/api/facebook-video-download-api) |

> Failed extractions (private/deleted posts, YouTube live streams, Instagram Stories) cost 0 credits — credits are refunded automatically.

## HTTP API

Same account, same key:

```bash
curl -X POST https://api.soclip.dev/v1/media \
  -H "Authorization: Bearer sc_live_your_api_key" \
  -H "Content-Type: application/json" \
  -d '{"url":"https://www.youtube.com/watch?v=jNQXAC9IVRw"}'
```

## Guides & Integrations

- [Fix yt-dlp "Sign in to confirm you're not a bot" on a Server](https://soclip.dev/guides/yt-dlp-youtube-sign-in-confirm-not-a-bot)
- [Self-Hosted yt-dlp vs Video Download API: Cost Breakdown](https://soclip.dev/guides/yt-dlp-vs-video-download-api)
- [Download YouTube MP4 & MP3 in Python Without yt-dlp](https://soclip.dev/guides/download-youtube-video-mp4-mp3-python)
- [Transcribe YouTube, TikTok & Instagram Videos with Whisper](https://soclip.dev/guides/transcribe-youtube-tiktok-instagram-videos-whisper)
- [n8n Audio Extraction & Transcription Workflow](https://soclip.dev/guides/n8n-youtube-video-audio-transcription-workflow)
- [All Developer Guides](https://soclip.dev/guides)

## Pricing

1 credit = $0.001. Each successful media extraction costs 2 credits ($0.002). Credits never expire. Get started with free trial credits at [https://soclip.dev](https://soclip.dev).

## MCP (Claude Desktop / Cursor)

```json
{
  "mcpServers": {
    "soclip": {
      "command": "npx",
      "args": ["-y", "soclip-mcp"],
      "env": { "SOCLIP_API_KEY": "sc_live_your_api_key" }
    }
  }
}
```

If you already ran `soclip config set-key`, the `env` block can be omitted.

## Documentation

- Full docs: <https://soclip.dev/docs>
- Plain-text docs for AI agents: <https://soclip.dev/llms.txt>
- MCP package: [`soclip-mcp`](https://www.npmjs.com/package/soclip-mcp)

## License

MIT License &copy; 2026 [soclip](https://soclip.dev)
