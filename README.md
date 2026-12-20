# Seek

A fast, private, keyboard-first launcher and file search for Windows. Press **Alt+Space**, type, hit Enter.

Everything runs locally: no telemetry, no accounts. Seek never executes files itself; it asks Windows to open them, as Explorer would. The only network request is the update check (GitHub). By default Seek checks in the background and notifies you; in Settings → About you can switch to "Install automatically" or "Off" (then only the "Check for updates" button contacts GitHub).

**Version:** v0.3.6

## Download

**[Download Seek v0.3.6 for Windows (installer)](https://github.com/Rohit-1123/Seek/releases/download/v0.3.6/Seek_0.3.6_x64-setup.exe)**

Requires Windows 10/11. All releases: [Releases](https://github.com/Rohit-1123/Seek/releases).

## What it does

- Instant file and folder search across all fixed drives (exact, prefix, substring, fuzzy and typo-tolerant).
- Inline filters: `ext:pdf`, `type:video`, `size:>100mb`, `modified:today`, `path:projects`.
- Content search for text, Markdown, CSV, source code, `.docx` and PDF.
- Launches Start Menu, Desktop and Store apps.
- Preview panel and file actions (open, reveal, copy, rename, copy the file itself, move, delete to Recycle Bin, favourite).
- Settings for shortcut, theme, indexing rules and privacy, including hiding Seek from screen sharing and recordings.
- Drag the search window anywhere; Seek remembers the spot (reset in Settings → Appearance).
- Pin a file to the top of a specific search (Ctrl+K), recent folders on the start screen, a built-in calculator (`(2+3)*4`) and unit converter (`5 km in miles`), system commands (`lock`, `sleep`, `empty recycle bin`), drag and drop of results into other apps, and `>` to open commands.
- Update notices (Windows notification, search-window banner, Settings), with optional automatic install (Settings → About).

## Architecture

```
 React + TypeScript UI (Vite, Tailwind)        Tauri 2 shell (Rust)
 ┌───────────────────────────────┐   invoke   ┌──────────────────────────────────┐
 │ Search palette · Preview ·    │ ─────────► │ lib.rs   windows, tray, shortcut │
 │ Settings window               │ ◄───────── │ index.rs in-memory index + watcher│
 └───────────────────────────────┘   events   │ search.rs / filter.rs  ranking   │
                                              │ content.rs  FTS5 text extraction │
                                              │ apps.rs · ops.rs · preview.rs    │
                                              │ store.rs    settings, favourites │
                                              └───────────────┬──────────────────┘
                                                              │
                                                     SQLite (durable copy)
```

- **Queries never touch the disk**: they scan an in-memory index; SQLite is only the persistent copy.
- A background scanner and file-system watcher (batched events) keep the index current at low priority.
- Commands that act on a path only accept paths present in the index.
- The search window is unloaded after 5 idle minutes to keep memory low (~58 MB idle).

## How to use

**Install:** download the installer above and run it (WebView2 runtime required; included in Windows 11).

| Key | Action |
| --- | --- |
| Alt+Space (configurable) | Show / hide |
| Up / Down | Move selection |
| Enter | Open |
| Ctrl+Enter | Reveal in Explorer |
| Ctrl+C | Copy the file (paste it anywhere) |
| Ctrl+Shift+C | Copy full path |
| Ctrl+K | Action menu |
| Tab | Toggle preview |
| Esc | Back / hide |

Closing the window does not quit Seek; use the tray icon's **Quit**.
Data lives in `%APPDATA%\app.seek.desktop`; delete it to wipe everything Seek knows.
