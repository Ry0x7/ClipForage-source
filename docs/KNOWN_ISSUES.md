# Known issues

As of 0.1.0. Last live check: 2026-10-06 (Windows 11, yt-dlp 2026.08.19). Design limits are in [Architecture section 7](ARCHITECTURE.md#7-non-goals--known-limitations).

**High** breaks a main feature, **Medium** has a workaround, **Low** is rare or cosmetic.

## Not tested yet

- **Medium** Dropping a dragged file onto an editor timeline.
- **Medium** Importing transparent `.key.webm` into Premiere, Resolve or CapCut.
- **Low** The Resolve in-app script, the Premiere UXP spike, the live Pexels API, the `anthropic` backend and its `auto` fallback, `setup` downloads, cookies from a real browser, real OS dark mode and non-Chromium browsers.

## Search

- **Medium** `--shorts` drops anything over 60 s or with no known length, so Internet Archive never appears. YouTube orientation is unknown, so YouTube results come first, unsorted.
- **Medium** `--kind audio_music --cleared-only` often finds little. Cleared sources are mostly CC samples and netlabel tracks; big cleared libraries are links only.
- **Low** Audio searches can still show mixtapes or podcasts, and can push a relevant Internet Archive item down.
- **Low** Internet Archive results show no length in the CLI.

## YouTube and downloads

- **High** YouTube changes often break yt-dlp. Update yt-dlp, run `clipforage doctor`, and try `--cookies-from-browser`.
- **Medium** Clips run through ffmpeg with little progress and can take minutes. HTTP clips stop after 300 s (`--max-wall-s`).
- **Low** yt-dlp needs Deno or Node. `setup` installs Deno.
- **Low** The under-4-minutes search filter is undocumented and may stop working.
- **Low** YouTube's best mp4 is often AV1, so H.264 is preferred.
- **Low** Vimeo and similar sites often need a login.

## Keyout

- **Medium** `ffprobe` shows `yuv420p` for `.key.webm` even though alpha is there. Use `ffprobe -c:v libvpx-vp9` to see `yuva420p`.
- **Low** Despill also fades real green. Preview can be slow on large frames.

## Providers

- **Medium** Freesound API terms are non-commercial by default.
- **Medium** Mixkit, LottieFiles and Know Your Meme can break without notice ([Scraping layer](ARCHITECTURE.md#scraping-layer)).
- **Medium** LottieFiles gives no license. Mixkit states the video tier only for some items.
- **Low** Openverse downloads from Flickr can time out. Some previews are large or unplayable, and Pixabay images and fonts have none.
- **Low** Old Pixabay image links can expire.
- **Low** The meme name index builds on first use (about 40 s). Run `clipforage recall --online "<query>"` once.
- **Low** Nested and percent-encoded Know Your Meme pages are not indexed.
- **Low** Phrases across four or more caption lines don't match. Auto-captions have errors.
- **Low** No KLIPY or Giphy.

## Safe search and rights

- **Medium** [Safe search](ARCHITECTURE.md#safe-search-pipeline) is a blocklist, so it can miss things or hide harmless ones. YouTube gives no age rating in search.
- **Medium** Rights labels trust the uploader. Some Internet Archive commercial tracks are tagged public domain.

## Web app and editors

- **Medium** No green-screen preview for YouTube results. Download first, then use **Key out** in History.
- **Medium** Drag-out needs Chrome or Edge and an earlier download. The editor gets a copy.
- **Medium** `resolve-import` needs external scripting set to **Local** ([Editors](EDITORS.md)).
- **Low** YouTube previews embed `youtube-nocookie.com` directly.
- **Low** The preview proxy's same-site check uses a short domain suffix list.
- **Low** `--allow-remote` has no auth and can't be used with `--reload`.

## Platform

- **Low** On macOS, install ffmpeg yourself. Windows and Linux get a rolling BtbN build.
- **Low** On Windows, stop `clipforage serve` before `uv sync`.
- **Low** Saving settings can move a `config.toml` comment.
- **Low** Plugins are trusted code. A failed one retries after restart.
