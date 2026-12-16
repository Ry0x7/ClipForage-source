# Editor integrations

Downloads go to one library folder (default `~/Downloads/clipforage`, set by `[library] dir`). Each file has a `<file>.json` with its license, attribution and source.

## DaVinci Resolve

Both methods import into a media pool bin called `clipforage`. Resolve must be running with a project open.

- `clipforage resolve-import`, from a terminal.
- `scripts/resolve/clipforage_import.py`, from **Workspace > Scripts**. It doesn't need ClipForage installed.

### Setup for `resolve-import`

Set Preferences > System > General > **External scripting using** to **Local**. Resolve documents this for Studio; the free version wasn't tested. The in-app script doesn't need it.

ClipForage looks for Resolve's scripting files here:

| OS | `RESOLVE_SCRIPT_API` | `RESOLVE_SCRIPT_LIB` |
| --- | --- | --- |
| Windows | `%PROGRAMDATA%\Blackmagic Design\DaVinci Resolve\Support\Developer\Scripting` | `C:\Program Files\Blackmagic Design\DaVinci Resolve\fusionscript.dll` |
| macOS | `/Library/Application Support/Blackmagic Design/DaVinci Resolve/Developer/Scripting` | `/Applications/DaVinci Resolve/DaVinci Resolve.app/Contents/Libraries/Fusion/fusionscript.so` |
| Linux | `/opt/resolve/Developer/Scripting` | `/opt/resolve/libs/Fusion/fusionscript.so` |

If Resolve is installed somewhere else, set the variable yourself:

```powershell
$env:RESOLVE_SCRIPT_LIB = "E:\davinci\fusionscript.dll"
```

### Options

```sh
clipforage resolve-import                       # new files only
clipforage resolve-import --library D:\clips    # another folder
clipforage resolve-import --bin "memes"         # another bin
clipforage resolve-import --all                 # include files already in the bin
clipforage resolve-import --recursive           # include subfolders
```

It lists imported, skipped and failed files. It exits 1 if Resolve can't be reached, no project is open or the folder is missing. Failed files alone don't change the exit code. Sidecars, partial downloads and hidden files are ignored.

### In-app script

Copy the script into the `Utility` folder below, restart Resolve, then run **Workspace > Scripts > clipforage_import**.

| OS | Current user | All users |
| --- | --- | --- |
| Windows | `%APPDATA%\Blackmagic Design\DaVinci Resolve\Support\Fusion\Scripts\Utility` | `%PROGRAMDATA%\Blackmagic Design\DaVinci Resolve\Fusion\Scripts\Utility` |
| macOS | `~/Library/Application Support/Blackmagic Design/DaVinci Resolve/Fusion/Scripts/Utility` | `/Library/Application Support/Blackmagic Design/DaVinci Resolve/Fusion/Scripts/Utility` |
| Linux | `~/.local/share/DaVinciResolve/Fusion/Scripts/Utility` | `/opt/resolve/Fusion/Scripts/Utility` |

It reads your library folder from `config.toml`, imports new files only, skips subfolders and prints to Workspace > Console.

### Metadata and limits

Each clip's **Comments** (or **Description** if that fails) gets:

```text
<license> | <attribution_text> | <source_url>
```

- Metadata is written once, at import.
- "Already imported" checks exact paths in the target bin only, so moved files or clips import again.
- Deleting a file doesn't remove its clip.
- Tested only on Resolve Studio 21.1.0.14 for Windows. There, `ImportMedia` accepted plain paths but not the documented dict form, so both are tried.

## Transparent `.key.webm` files

`clipforage keyout <history-id|file>`, or **Key out** in History, writes a VP9 WebM with alpha next to the source.

**Transparency in Premiere, Resolve and CapCut is untested.** If keyed areas show as black:

- Check the alpha with `ffmpeg -c:v libvpx-vp9 -i name.key.webm`. It should report `yuva420p`. The built-in decoder drops alpha.
- Or import the original and use your editor's chroma keyer.

ProRes 4444 export isn't available.

## Premiere Pro

There is no supported panel yet. Either:

- Import the library folder (File > Import or the Media Browser).
- Drag a saved file from the web app in Chrome or Edge. Premiere gets a copy. Dropping onto the timeline is untested.
