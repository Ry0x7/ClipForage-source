![ClipForage: find your next edit. Pixel-art folder of footage and a video-editing timeline.](docs/img/pixel-banner.png)

# ClipForage

[![CI](https://github.com/Ry0x7/ClipForage-source/actions/workflows/ci.yml/badge.svg)](https://github.com/Ry0x7/ClipForage-source/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE) [![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-blue.svg)](https://www.python.org/downloads/)

**Find footage, memes and sounds for your next edit in one place.**

ClipForage is a free app for video editors. It searches YouTube and free stock libraries, shows each result's license, and downloads what you pick. It runs on your computer and opens in your browser. No coding or API key needed to start.

![ClipForage web UI](docs/img/web-ui.png)

> **Alpha.** Searches and downloads depend on the source. Some things are untested: see [known issues](docs/KNOWN_ISSUES.md).

## What can I find?

| For your edit | Try searching for | What you can do |
|---|---|---|
| Memes and green screens | `crying cat`, `green screen explosion` | Preview, download, remove green backgrounds |
| B-roll | `rain city`, `ocean sunset` | Filter by orientation or length |
| Music and sound effects | `lofi`, `whoosh`, `applause` | Download tracks or effects |
| Images, fonts and overlays | `paper texture`, `handwriting` | Some sources need keys |
| A spoken line | `never gonna give you up` | Download that moment from captions |

## Install

First get **uv** and **Git**.

```powershell
# Windows (PowerShell)
winget install --id astral-sh.uv -e
winget install --id Git.Git -e
```

```sh
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh
# then install Git (https://git-scm.com/downloads)
# macOS also needs ffmpeg: brew install ffmpeg
```

Reopen the terminal, then:

```sh
uv tool install --python 3.12 git+https://github.com/Ry0x7/ClipForage-source
uv tool update-shell
```

Reopen it once more, then:

```sh
clipforage setup    # gets the media tools
clipforage serve    # opens http://127.0.0.1:8765
```

Keep that window open while you use the app. Next time, only `clipforage serve` is needed. **Ctrl+C** stops it.

## Your first download

1. In **Search**, type something like `crying cat` and click **Search**.
2. Click a thumbnail to preview it. Check its rights badge.
3. Click **Download**. Files land in `Downloads/clipforage`.

Each file gets a `.json` with its source and credit details. **The MIT license covers the app, not what you download.** Check the source before you publish.

## Troubleshooting

| What you see | What to try |
|---|---|
| `uv`, `git` or `clipforage` not found | Reopen the terminal. For `clipforage`, run `uv tool update-shell` first |
| Page will not load | Run `clipforage serve` and leave it open |
| Port 8765 is busy | `clipforage serve --port 8766` |
| Missing ffmpeg or Deno | `clipforage setup`, then `clipforage doctor` |
| No results, or asks for a key | Try another source, or add a key in **Settings** |

## Providers

| Provider | Kinds | Key |
|---|---|---|
| youtube (yt-dlp search) | video, audio_music, audio_sfx | none |
| openverse | image, audio | none (optional token) |
| wikimedia | image, gif, video, audio | none |
| internet_archive | video, image, audio | none |
| pexels | video, image | required |
| pixabay | video, image | required |
| freesound | audio (SFX, music) | required |
| google_fonts | font | required |
| mixkit (scraped) | video, audio_sfx | none |
| lottiefiles (scraped) | overlay, template | none |

## What it will not do

It doesn't host or re-host content, ship API keys, crawl websites or generate memes. It isn't a general-purpose YouTube downloader.

## Docs

- [Usage](docs/USAGE.md): command line, settings, rights, safe search, AI assist
- [Editors](docs/EDITORS.md): DaVinci Resolve, Premiere Pro
- [Known issues](docs/KNOWN_ISSUES.md)
- [Architecture](docs/ARCHITECTURE.md) and [Providers](docs/PROVIDERS.md)
- [Contributing](CONTRIBUTING.md)

## Support

ClipForage is free. If it saves you time, you can [support it on Ko-fi](https://ko-fi.com/ry0x7).

## License

MIT, see [LICENSE](LICENSE) and [DISCLAIMER.md](DISCLAIMER.md).
