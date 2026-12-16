# ClipForage architecture

For contributors. See [CONTRIBUTING.md](../CONTRIBUTING.md) for setup and [KNOWN_ISSUES.md](KNOWN_ISSUES.md) for limits.

## 1. Context

An editor types a query. ClipForage sends it to provider APIs and to YouTube (through yt-dlp), shows results with their licenses, and downloads the chosen file into a library folder the editing app imports from.

## 2. Containers

Everything runs on the user's machine. There is no server we host.

```mermaid
flowchart LR
    cli[Typer CLI] --> service[service.py]
    web[Web UI] --> api[FastAPI] --> service
    service --> registry[Provider registry] --> providers[Providers]
    service --> download[Download: yt-dlp + ffmpeg] --> lib[(Library folder + sidecar JSON)]
    service --> cache[(cache.db)]
```

The CLI and web API share one service layer that doesn't import Typer. The web UI is plain JavaScript with no build step.

| Path (`src/clipforage/`) | Holds |
|---|---|
| `service.py` | Search, downloads, keyout, phrase search |
| `providers/` | One module per source, plus `registry.py` |
| `download/` | yt-dlp and HTTP downloads, sidecars, ffmpeg and Deno setup |
| `phrase/` | Caption fetch and subtitle parsing |
| `assist/` | Optional LLM backends |
| `editors/resolve.py` | DaVinci Resolve import |
| `web/` | FastAPI app, job queue, static UI |
| `rights.py`, `safesearch.py`, `scrape.py`, `recall*.py` | Cross-cutting logic |

## 3. Provider plugin contract

```python
class Provider(Protocol):
    id: str
    kinds: frozenset[Kind]
    requires_key: bool

    def search(self, query: str, kind: Kind, filters: SearchFilters) -> list[Asset]: ...
    def resolve(self, asset: Asset) -> DownloadPlan: ...
    # optional: download(plan, dest) -> DownloadResult
```

The models are in `models.py`. Map unsure licenses to `"unknown"` and `commercial_ok=None`. Adding a provider is covered in [CONTRIBUTING.md](../CONTRIBUTING.md#adding-a-provider-in-5-steps).

### Provider plugins

Other packages can add providers without forking:

```toml
[project.entry-points."clipforage.providers"]
demo = "mf_demo:DemoProvider"
```

The entry point is a `Provider` instance, class or zero-argument factory. A broken plugin or duplicate id is reported and skipped. Plugins run in-process with no sandbox.

## 4. Main data flow

```mermaid
sequenceDiagram
    actor Editor
    participant S as Service
    participant C as cache.db
    participant P as Providers
    participant L as Library
    Editor->>S: search
    S->>C: cached?
    S->>P: search on a miss
    S-->>Editor: filtered, ranked results with rights
    Editor->>S: get (optional clip and quality)
    S->>P: resolve
    S->>L: media + sidecar JSON
    S->>C: history
```

- The cache stores **raw** results. Filters and safe search run again on every hit.
- Empty results are only cached for providers that set `cache_empty_results`, because an empty answer is often a temporary failure.
- Results are mixed across providers, weighted by style and kind, so one source can't fill the list. See `service.provider_weight`.
- One provider failing becomes a warning, never a failed search.

## 5. Cross-cutting concerns

**Keys.** From `config.toml` or `CLIPFORAGE_<PROVIDER>_KEY` (env wins). None are shipped. Providers without one are hidden.

**Cache.** SQLite in the user data folder. TTL is per provider: 24 hours for Pixabay (their terms) and scraped sources, 1 hour by default.

**Binaries.** ffmpeg and Deno are never committed. `setup` downloads them, and `doctor` checks them.

**Rights.** `rights.classify` walks a rule table and the first match wins.

**Testing.** pytest with recorded fixtures through respx. CI makes no live calls; `live` tests are opt-in.

### Safe search pipeline

On by default. Providers that can filter are asked to. Then `safesearch.is_explicit` matches whole words from `providers/data/safesearch_terms.json`: strong terms anywhere, mild terms in titles and tags only, after removing allowed phrases.

### Scraping layer

Allowed only for the sites in [PROVIDERS.md](PROVIDERS.md). Every request goes through `scrape.py`, which checks robots.txt (including redirects), waits at least 1 second per host and sends an honest User-Agent. One page per search, no crawling. Know Your Meme's `/search` is never requested.

### Web security

Local, single user, **no authentication**.

- Binds to loopback. Another host needs `--allow-remote`, which also turns off the `Host` check and adds no auth.
- Writes need the `X-Clipforage: 1` header, which blocks cross-site form posts.
- The preview proxy only fetches URLs already in the search cache.
- File routes only serve history entries inside the library folder.
- Settings never return raw API keys.

## 6. Decisions

| ID | Decision | Why |
|---|---|---|
| D1 | Python 3.12, uv, Typer, FastAPI | yt-dlp is Python |
| D2 | `Provider` protocol and registry | Sources change often |
| D3 | APIs first; scraping only for an allowlist | Fragile and terms-sensitive |
| D4 | Fetch ffmpeg and Deno at setup | Size and licensing |
| D5 | Users bring their own keys | Shipped keys get revoked |
| D6 | SQLite cache, folder plus sidecar JSON | Folder import works in every editor |
| D7 | Show rights on every result, host nothing | Legal risk |
| D8 | AI assist optional and off | Cost and privacy |
| D9 | Safe search on by default | Not every provider filters |

## 7. Non-goals & known limitations

- No hosted service, proxy or bundled credentials.
- No crawling.
- No license guarantee. The rights label is a guess from the source's text.
- Safe search can miss things.
- YouTube changes can break yt-dlp at any time.
- No Premiere panel yet, and no folder watcher: editors already import folders.
- Chroma key is one-colour green with a tolerance slider, not a keying editor.
