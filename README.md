# AURA

A quieter way to the web.

AURA is a lightweight, privacy-focused desktop browser built with [Tauri 2](https://tauri.app), Rust, React and TypeScript. It uses the operating system's webview (WebView2 on Windows, WKWebView on macOS, WebKitGTK on Linux) instead of bundling a Chromium runtime, and manages renderer memory with its Power Saver system.

## Requirements

- Node.js 20+ and npm
- Rust (stable) with the platform build tools
  - Windows: Visual Studio Build Tools with the MSVC C++ workload, WebView2 runtime
  - macOS: Xcode command line tools
  - Linux: `webkit2gtk-4.1`, `libayatana-appindicator3` and the usual Tauri 2 dependencies

## Run

```text
npm install
npm run tauri dev
```

Production build:

```text
npm run tauri build
```

The frontend alone can be checked with `npm run build` (TypeScript + Vite).

## What is implemented

- **Real browsing in system webviews.** Each tab that needs a page gets its own child webview rendered by the OS webview. The privileged AURA interface is a separate webview and never loads arbitrary sites.
- **Tabs** with create, switch, close, per-tab history (back/forward is driven by AURA's own history, not the webview's), loading/stop, reload, and home.
- **Address/search bar** that distinguishes addresses from searches (with a live hint), supports DuckDuckGo, Brave Search, Startpage and Ecosia, strips common tracking parameters, and shows recent history and bookmarks as suggestions.
- **Session persistence** in SQLite: open tabs, their history and the active tab are restored on launch; startup behavior is configurable (restore session or start page).
- **Power Saver**
  - Global toggle.
  - Configurable discard timeout: 30 seconds, 1 minute, 5 minutes, 15 minutes.
  - When enabled, keeps a single active renderer: inactive tabs are unloaded and restored when selected. With Power Saver off, inactive tabs are still discarded after the configured timeout.
  - Per-tab "keep awake" protection, plus automatic exemptions for tabs with active downloads.
  - Media-aware: a tab playing audio/video is never unloaded (checked before discarding; uncertainty keeps the tab loaded).
  - Discarded, active and protected tabs are shown distinctly in the tab strip.
- **Privacy**
  - Ad and tracker host filtering using bundled lists, injected at document start into every frame (fetch, XHR, beacon, WebSocket, EventSource and DOM element hooks plus cosmetic CSS), with top-level navigation blocking.
  - Ad blocker and tracker protection toggles, and a privacy report showing the filter list size and blocked requests for the active page.
  - No analytics, no telemetry, no polling, no remote calls for filtering.
- **Bookmarks** (SQLite-backed, toggle from the toolbar, open/remove from the bookmarks sheet and address bar suggestions).
- **Downloads** are handed to the native webview download flow and tracked in the downloads sheet with their state.
- **Settings** that persist locally: appearance, theme, search engine, ad blocker, tracker protection, startup behavior, homepage (AURA start page or custom address), recent sites, Power Saver and discard timeout.
- **Two appearance modes**, CLEAR GLASS and LIQUID GLASS, with light and dark themes. The window is transparent and undecorated with native acrylic blur on Windows and CSS glass styling on top.
- **Keyboard shortcuts**: Ctrl/Cmd+T (new tab), Ctrl/Cmd+W (close tab), Ctrl/Cmd+L (address bar), Ctrl/Cmd+R (reload), Ctrl/Cmd+1-9 (select tab), Ctrl/Cmd+Tab and Ctrl/Cmd+Shift+Tab (cycle tabs), Alt+Left/Right (back/forward), Escape (close overlay / stop loading).

## Remaining work

Not implemented yet, and not presented as if they were:

- Tab reordering by drag
- Popup windows (new-window requests are redirected into the current tab)
- Download pause/resume/cancel from the downloads sheet
- Find in page and zoom controls
- Extensions, private/incognito windows, password autofill
- Per-site permission prompts (microphone, camera, notifications)
- Packaging and testing on macOS and Linux (the code is cross-platform, but only Windows was built and measured here)
- Network-level ad blocking (see limitations)
- Sync or accounts of any kind

## Known limitations

- Filtering happens inside the page (script hooks) and on top-level navigation only. The system webviews do not expose a full network interception API, so requests issued by the browser engine itself (for example some parser-issued or first-party requests) can still reach their host. Filtering is local and never sends data anywhere.
- The native webview owns its internal history; AURA keeps a parallel history so back/forward work across sleeps and restores, but webview-internal entries (like form resubmissions) are not part of it.
- `target="_blank"` links and `window.open` are redirected into the current tab because AURA does not create popup windows.
- Downloads use the native webview download flow; AURA lists them but does not provide pause/resume.
- Session cookies and site storage are kept by the webview runtime, not by AURA.
- On Windows 10 there is no Mica; AURA falls back to acrylic blur where available and to CSS glass otherwise.
- Only http(s) pages can be opened; `file:`, `javascript:` and other schemes are rejected.

## Architecture

```text
src/            React + TypeScript interface
  components/   tab strip, toolbar, address bar, sheets, toasts
  pages/        AURA start page
  hooks/        browser state, settings, hotkeys, layout reporting
  services/     typed bridge to Rust (invoke + events)
  types/        shared frontend types
  styles/       glass UI (CLEAR / LIQUID, light / dark)
src-tauri/src/
  browser/      core state, webview lifecycle, commands
  tabs/         tab model and history
  navigation/   input classification, search engines, tracking params
  storage/      SQLite (settings, session, bookmarks, history, downloads)
  settings/     settings model and validation
  privacy/      filter lists and injected protection script
  downloads/    download records
  power.rs      Power Saver scheduler (event-driven, no polling)
  probe.rs      internal, environment-gated memory measurement
```

The Rust core owns all browser state. The React interface receives full state snapshots over `aura://browser` events and sends commands over a narrow typed API. Content webviews are isolated from the interface: only the `main` webview is part of the AURA capability.

## Memory measurements

Measured with AURA's internal probe (`AURA_PROBE`) on the development machine: Windows 10 Pro 19045, 3.6 GB RAM, WebView2 158.0.4370.61. The probe opens five real sites (Wikipedia, rust-lang.org, MDN, Hacker News, BBC News), waits for them to finish loading, records the working set of the AURA process tree (AURA plus every WebView2 process it owns), then turns Power Saver on and records it again. Figures below are from the release build; the debug build measured the same within noise.

| Phase | Working set | Renderers |
| --- | --- | --- |
| Baseline (AURA interface only, start page) | ~459 MB | 0 |
| Power Saver off - 5 sites loaded | ~1183-1231 MB | 5 |
| Power Saver on - 4 of 5 tabs discarded | ~856-909 MB | 1 |

Turning Power Saver on releases roughly 320-370 MB (about 27-30%) with five tabs open, by closing four renderers. What remains is dominated by the WebView2 runtime itself (browser, GPU and utility processes plus the interface renderer), not by AURA's Rust code - the release build was not measurably smaller than the debug build.

Two WebView2 memory tweaks were measured and rejected:

- `--enable-low-end-device-mode`: about 5% lower across repeated runs (average 1240 MB -> 1169 MB with the same five sites), not worth its rendering-quality tradeoffs.
- `--js-flags=--max-old-space-size=128`: no improvement (1215.6 MB).

The probe must run with no other AURA window open: WebView2 shares its process tree per profile, and a second instance makes the measured tree incomplete.

Reproduce it with:

```text
$env:AURA_PROBE="on"; .\target\release\aura.exe
```

The probe writes its report to `%TEMP%\aura-memory-report.json` (override with `AURA_PROBE_OUT`) and exits when finished.

