<p align="center">
  <img src="static/logo_big.png" width="96" alt="mdview logo">
</p>

<h1 align="center">mdview</h1>

<p align="center">
  <strong>Read Markdown files like webpages — a 3 MB viewer &amp; editor.</strong> Double-click any .md file to open it instantly, press F2 to edit in place.<br>
  Windows · macOS · Linux · Android &nbsp;|&nbsp; Built with Rust + WebView2, no Electron
</p>

<p align="center">
  <a href="https://www.mdpeek.net/">Website</a> ·
  <a href="https://github.com/mdview2026/mdview/releases/latest">Download</a> ·
  <a href="https://www.mdpeek.net/changelog.html">Changelog</a> ·
  <a href="https://www.mdpeek.net/blog/">Blog</a> ·
  <a href="docs/facts.md">Docs</a>
</p>

<p align="center">
  <a href="README.md">English</a> ·
  <a href="README.ja.md">日本語</a> ·
  <a href="README.es.md">Español</a> ·
  <a href="README.fr.md">Français</a>
</p>

> **Note:** The international edition of **mdview** has been renamed to **mdpeek**. Its official website is now [mdpeek.net](https://www.mdpeek.net).

---

Most of the time you open a `.md` file, you just want to **read** it — a README, some notes, an AI-generated answer. Booting a full editor for that is overkill. mdview opens it instantly like a webpage, and when you do need to edit, `F2` gives you Obsidian-style WYSIWYG right inside the same window — no mode switch to another app.

<p align="center">
  <a href="https://youtu.be/9snz7Lhyokg" title="mdview — Open Markdown files like a web page">
    <img src="https://i.ytimg.com/vi/9snz7Lhyokg/maxresdefault.jpg" alt="mdview demo video — double-click a .md file and read it like a webpage" width="640">
  </a>
</p>

**More short demos:** [Tabs & `Ctrl+Tab`](https://youtu.be/CkzQVBAAamc) · [Mermaid fullscreen](https://youtu.be/fTbM_msg9Q0) · [KaTeX math](https://youtu.be/eqD_Flb6f2s) · [Find & zoom](https://youtu.be/K94Vp3zFK1U) · [Code blocks & tables](https://youtu.be/vLYCcgMpoLw) · [Dark mode & 9 themes](https://youtu.be/RqUUiXgvsEo) · [85-second intro](https://youtu.be/t85oxBKi3AU) · [YouTube channel](https://www.youtube.com/@mdview-d5x)

- **Tiny app.** 3 MB installer, opens in under a second, zero configuration
- **Tabbed preview (2.0).** Every document in one window — `Ctrl+Tab` to switch, scroll & edit state preserved
- **Zero clutter.** Clean full-page reading — no toolbars, no sidebars you didn't ask for
- **Edit in place.** `F2` Obsidian-style WYSIWYG, `F3` dual-column with live preview
- **100% local** — no account, no ads, your files never leave your computer

<p align="center">
  <img src="web_en/img/shots125/gallery-01-hero.png" alt="mdview rendering a Markdown file like a webpage — outline panel on the left, headings, lists, tables and a highlighted code block" width="1080">
</p>

## Download

| Platform | Community (free forever) | Pro ($9.99 lifetime) |
|---|---|---|
| Windows 10/11 | [mdview-setup-en-latest.exe](https://github.com/mdview2026/mdview/releases/latest/download/mdview-setup-en-latest.exe) | [mdview-setup-pro-en-latest.exe](https://github.com/mdview2026/mdview/releases/latest/download/mdview-setup-pro-en-latest.exe) |
| macOS 11+ | [mdview-macos-en-latest.dmg](https://github.com/mdview2026/mdview/releases/latest/download/mdview-macos-en-latest.dmg) | [mdview-macos-pro-en-latest.dmg](https://github.com/mdview2026/mdview/releases/latest/download/mdview-macos-pro-en-latest.dmg) |
| Linux x86_64 | [mdview-linux-en-latest.tar.gz](https://www.mdpeek.net/download/mdview-linux-en-latest.tar.gz) | [mdview-linux-pro-en-latest.tar.gz](https://www.mdpeek.net/download/mdview-linux-pro-en-latest.tar.gz) |
| Android 7.0+ | [mdview.apk](https://www.mdpeek.net/download/mdview.apk) | — |

Both editions are the same product and overwrite each other on install — switch anytime. Android is Community only.

> **SmartScreen warning?** Windows flags apps without an expensive code-signing certificate. Click **More info → Run anyway**. mdview runs entirely locally and uploads nothing.

## Why mdview

You double-click a `.md` file to read it — not to boot an IDE. Think **Quick Look for Markdown**:

| | mdview | Typora / VS Code | Browser extension |
|---|---|---|---|
| Install size | **3 MB** | 100–400 MB | — (but needs a browser) |
| Double-click a .md file | **Instant** | 3–5 s of editor startup | Drag or copy-paste each time |
| Reading-first UI | **Zero chrome** | Toolbars, panels, tabs | Browser UI around it |
| Built for | **Reading** | Writing code / docs | Occasional preview |

They complement each other — keep your editor for writing, use mdview for the 90% of times you just read.

## What's new in 2.0

### Tabbed preview — every document, one window (Community & Pro)

Specs, API notes, meeting minutes and AI drafts stop piling up in the taskbar. Each tab is its own WebView, so switching never re-renders — scroll position and F2/F3 editing state stay exactly where you left them.

- `Ctrl+Tab` cycles, `Alt+1–9` jumps straight to a tab; drag to reorder, pin a tab, or close in bulk
- Double-click a file that's already open and mdview activates its tab instead of opening a second window
- Tabs, order and pinned state come back after a restart; background tabs are not pre-rendered, so cold start stays fast

### Version history — undo that survives the window (Pro)

mdview records a snapshot on every save, external change, entering/leaving edit mode and window close. Browse the timeline, name important versions, hide the noise, restore with one click, and diff any two versions side-by-side or inline. History lives in a local SQLite file and is never uploaded.

## Features

### Preview

- **Double-click to open** — installer auto-associates `.md` files; also `Ctrl+O`, drag-and-drop, and Explorer context menu
- **Live refresh** — save in any editor and the page re-renders instantly (SSE push), keeping your scroll position
- **Outline panel** — floating TOC with click-to-jump and scroll sync, plus **History** (grouped by day), **Favorites** and **Files** (browse sibling .md files like an explorer) tabs
- **Reading position memory** — reopens where you left off; single window per file
- **9 color themes + dark/light mode** — Glacier, Forest, Sunset, Typewriter… one right-click to switch
- **Type controls** — pick any installed font; `Ctrl+scroll` for font size, `Alt+scroll` for column width (real reflow, not bitmap zoom)
- **Customizable shortcuts** — preset key schemes to switch in one click; almost every action can be rebound
- **Full rendering** — tables with alignment, footnotes with back-links, local images, syntax-highlighted code blocks (copy / wrap / line numbers)
- **Export to PDF** and **single-file HTML** (images embedded, works offline), single-newline-as-break toggle, GBK/GB18030 encoding fallback, auto update checks

<table>
  <tr>
    <td><img src="web_en/img/shots125/gallery-02a-outline.png" alt="mdview outline panel highlighting the current heading while scrolling"></td>
    <td><img src="web_en/img/shots125/gallery-02b-history.png" alt="mdview history panel grouping recently opened Markdown files by day"></td>
  </tr>
  <tr>
    <td align="center"><sub>Outline tracks your scroll position</sub></td>
    <td align="center"><sub>History &amp; favorites, grouped by day</sub></td>
  </tr>
</table>

**9 color themes + dark mode**, one right-click to switch:

<table>
  <tr>
    <td><img src="web_en/img/shots125/gallery-03-themes-default.png" alt="mdview default light theme"></td>
    <td><img src="web_en/img/shots125/gallery-03-themes-dark.png" alt="mdview dark mode theme"></td>
    <td><img src="web_en/img/shots125/gallery-03-themes-glacier.png" alt="mdview Glacier theme, cool blue tones"></td>
    <td><img src="web_en/img/shots125/gallery-03-themes-typewriter.png" alt="mdview Typewriter theme, monospace style"></td>
  </tr>
  <tr>
    <td align="center"><sub>Default</sub></td>
    <td align="center"><sub>Dark</sub></td>
    <td align="center"><sub>Glacier</sub></td>
    <td align="center"><sub>Typewriter</sub></td>
  </tr>
  <tr>
    <td><img src="web_en/img/shots125/gallery-03-themes-sunset.png" alt="mdview Sunset theme, warm amber tones"></td>
    <td><img src="web_en/img/shots125/gallery-03-themes-forest.png" alt="mdview Forest theme, calm green tones"></td>
    <td><img src="web_en/img/shots125/gallery-03-themes-editorial.png" alt="mdview Editorial theme, magazine serif style"></td>
    <td><img src="web_en/img/shots125/gallery-03-themes-violet.png" alt="mdview Violet theme, purple tones"></td>
  </tr>
  <tr>
    <td align="center"><sub>Sunset</sub></td>
    <td align="center"><sub>Forest</sub></td>
    <td align="center"><sub>Editorial</sub></td>
    <td align="center"><sub>Violet</sub></td>
  </tr>
  <tr>
    <td><img src="web_en/img/shots125/gallery-03-themes-lychee.png" alt="mdview Lychee theme, soft red tones"></td>
    <td><img src="web_en/img/shots125/gallery-03-themes-mint.png" alt="mdview Mint theme, fresh mint tones"></td>
    <td><img src="web_en/img/shots125/gallery-03-themes-neon.png" alt="mdview Neon theme, vivid high contrast"></td>
    <td></td>
  </tr>
  <tr>
    <td align="center"><sub>Lychee</sub></td>
    <td align="center"><sub>Mint</sub></td>
    <td align="center"><sub>Neon</sub></td>
    <td></td>
  </tr>
</table>

### Editing

| Key | Mode | Edition |
|---|---|---|
| `F2` | **Live Edit** — Obsidian-style WYSIWYG inside the preview: formatting, links, tables (row/column ops), callouts | Pro |
| `F3` | **Dual-column edit** — source left, live preview right, scroll synced by section; `Tab` expands snippets; pasting an image/file auto-saves it to `.__assets/` and inserts the Markdown | Pro |
| `F4` / `Ctrl+E` | **External edit** — opens VS Code / Sublime / Notepad++ / Notepad (auto-detected) at the exact line of the selected text | Free |
| `Esc` / `Ctrl+W` | Close the window | Free |

<p align="center">
  <img src="web_en/img/shots125/gallery-04-editing.png" alt="mdview F3 dual-column editing: Markdown source on the left, live rendered preview on the right" width="1080">
</p>

**Live-preview plugins for Sublime Text & VS Code (Pro)** — the preview refreshes as you type, with two-way cursor and selection sync.

### Pro rendering

- **Mermaid diagrams** (flowcharts / sequence / Gantt) with a double-click fullscreen viewer — wheel zoom, drag pan
- **KaTeX math formulas** — inline `$...$` and block `$$...$$` LaTeX
- **Mind-map fullscreen view** — right-click "View as mind map": headings as branches, lists as leaves; scroll to zoom, drag to pan, click to collapse
- Rendering engines download once on first use, then work fully offline

<table>
  <tr>
    <td><img src="web_en/img/shots125/gallery-05a-mermaid.png" alt="Mermaid flowchart rendered by mdview Pro inside a Markdown document"></td>
    <td><img src="web_en/img/shots125/gallery-05b-katex.png" alt="KaTeX math formulas rendered by mdview Pro, BM25 equation in LaTeX"></td>
  </tr>
  <tr>
    <td align="center"><sub>Mermaid diagrams</sub></td>
    <td align="center"><sub>KaTeX math</sub></td>
  </tr>
</table>

## Pricing

| | Community | Pro |
|---|---|---|
| Price | **Free forever** (optional sponsorship) | **$9.99** one-time lifetime unlock (Gumroad: card / PayPal) |
| Core reading features | ✅ everything | ✅ everything |
| Tabbed preview (2.0) | ✅ | ✅ |
| Version history + diff | — | ✅ |
| Mermaid + KaTeX | — | ✅ |
| Live Edit (F2) + Dual-column edit (F3) | — | ✅ |
| Trial | — | 100 free opens, then a dismissible "Maybe Later" prompt — **never hard-locks** |

## Quick start

1. Download and run the installer (or the portable `mdview.exe`)
2. It automatically associates `.md` files (unbind anytime: right-click → Settings, or `mdview --unbind`)
3. Double-click any Markdown file and read

## Command line

```bash
mdview                     # run once: auto-associates .md files
mdview <file.md>           # preview a specific file
mdview --install           # add "Open with mdview" to the Explorer context menu
mdview --uninstall         # remove the context menu
mdview --settings          # settings window (association, recent files, editor)
mdview --unbind            # remove .md default association
mdview --help              # help
```

## Environment variables

| Variable | Description |
|---|---|
| `PORT` | HTTP server port (default: random free port, fallback 3456) |
| `MD_HTML=1` | Also output a rendered `.html` next to the `.md` file |
| `MD_HTML_OUTPUT=<path>` | Output the `.html` to a specific path |
| `MD_EDITOR` | Editor command for `F4` (e.g. `code --goto "{file}:{line}"`); auto-detected if unset |

## FAQ

<details>
<summary><strong>How do I open .md files on Windows?</strong></summary>

Install mdview once and it associates `.md` files for you. From then on, double-click any Markdown file and it opens rendered like a webpage — no editor, no browser extension, no configuration.
</details>

<details>
<summary><strong>Is mdview free?</strong></summary>

Yes. The Community Edition is free forever with the full reading experience, including the tabbed preview added in 2.0. The Pro Edition adds built-in version history with diff, Mermaid diagrams, KaTeX math and two editing modes (F2 Live Edit, F3 dual-column) for a one-time $9.99 lifetime unlock — with 100 free trial opens first, and a dismissible "Maybe Later" prompt after that. It never hard-locks.
</details>

<details>
<summary><strong>How is it different from Typora or VS Code?</strong></summary>

Typora and VS Code are editors — powerful, but heavy when you only want to read. mdview is a dedicated viewer: a 3 MB installer that opens in under a second and closes with `Esc`. Think Quick Look for Markdown. They complement each other.
</details>

<details>
<summary><strong>Does mdview upload my files?</strong></summary>

No. mdview runs 100% locally. It only starts a temporary server on `localhost` to render the page — your Markdown never leaves your computer. No account, no ads, no tracking.
</details>

<details>
<summary><strong>What are the system requirements?</strong></summary>

Windows 10/11 with the WebView2 runtime (preinstalled on Windows 11 and most Windows 10 PCs) · macOS 11 Big Sur or later · Linux x86_64 (Ubuntu / Debian / Fedora / Arch; GTK3 + WebKitGTK) · Android 7.0 or later.
</details>

## Tech stack

- **Language**: Rust (edition 2021)
- **GUI**: wry (WebView2) + tao
- **HTTP**: axum + tokio (localhost only)
- **Markdown**: embedded md4c
- **File watching**: notify + SSE live reload
- **Styling**: Tailwind CSS

## Contact

Questions, bug reports, licensing or anything else: **support@mdpeek.net**
