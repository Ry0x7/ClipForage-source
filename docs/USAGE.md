# Using ClipForage

The browser app covers everyday use. This page covers the command line and settings. From a clone, prefix commands with `uv run`.

## Commands

| Command | What it does |
|---|---|
| `version` | Print the version |
| `doctor` | Report ffmpeg, Deno, yt-dlp, yt-dlp-ejs and Claude Code. Always exits 0 |
| `setup [--tool ffmpeg\|deno] [--force]` | Download ffmpeg and Deno |
| `search QUERY` | Search. `--kind`, `--limit`, `--style`, `--commercial-only`, `--min-duration`, `--max-duration`, `--orientation`, `--provider`, `--no-cache`, `--no-expand`, `--no-related`, `--cleared-only`, `--unsafe`, `--shorts` |
| `get URL\|PROVIDER:ID` | Download mp4 (or `--mp3`). `--clip START-END`, `--out`, `--quality/-q`, `--cookies-from-browser`, `--max-wall-s` |
| `history [--limit]` | Recent downloads with their `#id` |
| `keyout ID\|FILE [--tolerance/-t 0-120] [--max-wall-s]` | Remove a green screen into a transparent WebM |
| `cache-clear` | Delete cached searches and captions (keeps history) |
| `phrase QUERY` | Find a spoken line. `--source`, `--within`, `--max-videos`, `--limit`, `--max-per-video`, `--no-cache`, `--unsafe` |
| `recall DESCRIPTION [--kind] [--max] [--online]` | Suggest meme names |
| `describe TEXT [--kind] [--style] [--backend] [--json]` | Optional AI assist |
| `links [--kind]` | Free sites with no search API |
| `resolve-import [--library] [--bin] [--only-new/--all] [--recursive]` | Import into DaVinci Resolve |
| `serve [--host] [--port] [--open/--no-open] [--reload] [--allow-remote]` | Run the web app |

## Search options

- `--style meme|green_screen|cinematic` steers YouTube and source order. Meme and green screen cap YouTube results at 2 minutes.
- `--quality 720` (`best` down to `360`) caps video height for YouTube downloads. Stock files ignore it.
- `--kind audio_music` and `audio_sfx` also search YouTube (tracks up to 15 minutes, effects up to 60 seconds).
- Searches also try known meme names: `dog in burning room` finds "this is fine". `--no-expand` turns that off.

## Phrase search

```sh
clipforage phrase "never gonna give you up" --source youtube
clipforage get <provider>:<id> --clip START-END
```

Internet Archive finds films by title, so name it first: `--within his_girl_friday`.

## Settings

The web **Settings** panel edits `config.toml`:

- Windows: `%APPDATA%\clipforage\config.toml`
- macOS / Linux: `~/.config/clipforage/config.toml`

```toml
[keys]
# pixabay = "your-pixabay-key"

[library]
dir = "D:/Footage/clipforage"

[download]
quality = "1080"

[search]
safe = true
```

Other tables are `[scrape]` and `[assist]`. Environment variables such as `CLIPFORAGE_PEXELS_KEY` and `CLIPFORAGE_SAFE_SEARCH` override the file.

## Rights labels

| Level | Examples |
|---|---|
| `clear` | CC0, public domain, Pexels / Pixabay license, Mixkit Free |
| `attribution` | CC BY, CC BY-SA, OFL, CC BY-ND (no edits) |
| `noncommercial` | CC BY-NC |
| `copyrighted` | Most YouTube uploads, "all rights reserved" |
| `unknown` | No license found, Mixkit Restricted, LottieFiles |

`--cleared-only` keeps `clear` and `attribution`. It reads the source's license text, so it isn't legal advice.

## Safe search

On by default. It hides results matching a word blocklist, and the count of hidden results is shown. Turn it off once with `--unsafe`, or for good with `[search] safe = false`. It can miss things and hide harmless ones.

## AI assist (off by default)

`describe` turns "cat crying at dinner table" into a meme name and search queries. Enable it with `enabled = true` under `[assist]`, then pick a `backend`:

| Backend | Needs |
|---|---|
| `claude_cli` | [Claude Code](https://claude.com/claude-code), signed in |
| `anthropic` | The `assist` extra and `CLIPFORAGE_ANTHROPIC_KEY` (untested against the live API) |
| `openai` | `CLIPFORAGE_OPENAI_KEY` or `OPENAI_API_KEY` |

The default, `auto`, tries them in that order. To install the extra:

```sh
uv tool install "clipforage[assist] @ git+https://github.com/Ry0x7/ClipForage-source"
```

Each call is billed to your account (about $0.01 to $0.02 through Claude Code). Only your description, kind and style are sent, and only when you run it. `[assist]` also accepts `model`, per-backend `<backend>_model` and `timeout_s`.

## Scraped sources

Mixkit, LottieFiles and Know Your Meme have no API, so ClipForage reads them directly. It checks robots.txt, waits between requests and caches results. These can break at any time. Turn them off with `[scrape] enabled = false`.

## Drag into an editor

In Chrome or Edge you can drag a saved download into a folder or editor. Dropping onto a timeline is untested. Importing the library folder always works: see [Editors](EDITORS.md).
