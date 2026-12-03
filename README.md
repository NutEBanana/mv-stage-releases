# MV Stage

**MV Stage** is a standalone Windows desktop multi-view browser and media client for watching up to 6 live or on-demand video streams simultaneously — solo or synchronized in a Watch Party with **MV Booth**.

> Download the latest Windows installer from the [**Releases**](https://github.com/NutEBanana/mv-stage-releases/releases/latest) page.

---

## Highlights & Technical Capabilities

- **Isolated Chromium Multi-View Rendering (`WebContentsView` + Widevine DRM):**
  Each tile runs in its own native Chromium `WebContentsView` with hardware-accelerated decoding, Widevine DRM support, and persistent site sessions — so web video players and authenticated streaming sites work natively without re-logging in every launch.
- **Built-in HLS & Direct Media Player:**
  Direct `.m3u8` (HLS) and `.mp4`/`.webm` streams play cleanly inside a lightweight embedded `hls.js` HTML5 player with automatic stall recovery and multi-track audio switching.
- **Open Addon Catalog Protocol (`manifest.json`):**
  Optionally connect compatible HTTP JSON metadata and catalog endpoints (`manifest.json`) for unified `Ctrl+K` search and browsing alongside direct URL loading and bookmarks. MV Stage does not bundle, host, or endorse any third-party addons or media sources.
- **Flexible Layouts & Drag-to-Resize Splitters:**
  Switch instantly between **Focus** (1 large primary tile + side stack) and **Equal Grid** layouts for 1–6 visible slots, with draggable horizontal and vertical split handles and instant `Max: 1` cycling without reloading background tiles.
- **Smart Audio Control:**
  Automatically routes audio to the focused tile, with per-tile volume & mute locks, a built-in WebAudio normalizer/compressor, and multi-language audio-track switching.
- **Cinema Video Fill & Ad Filtering:**
  Optional per-tile **Fill** mode expands embedded video players to fill each tile while hiding surrounding page clutter, paired with lightweight ad/popup request filtering.
- **Watch Party Sync (`mvstage://`):**
  Pair with an **MV Booth** room to host a synchronized multi-stream session, or join a friend's room in **Follower Mode** (syncing streams, layout, and playback while keeping your own local volume independent).
- **Zero-UAC Install & Automatic Delta Updates:**
  Installs per-user into `%LocalAppData%\Programs\` (no administrator elevation required) and checks for fast incremental updates on launch.

---

## Installation

1. Download **`MV-Stage-*-Setup.exe`** from [**Latest Release**](https://github.com/NutEBanana/mv-stage-releases/releases/latest).
2. Run the installer (installs for your user account with an optional Desktop shortcut).
3. Launch **MV Stage** — future updates download and install automatically on startup.

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl+K` | Open Discover / Search & Direct URL Omnibox |
| `1` – `6` | Focus tile 1–6 (switches active audio) |
| `[` / `]` | Cycle previous / next tile |
| `V` | Toggle Cinema Fill / Browse mode on focused tile |
| `M` | Mute / unmute focused tile |
| `N` | Toggle WebAudio normalizer & compressor |
| `F` | Toggle Focus / Equal Grid layout |
| `H` | Hide / show top bar |
| `F11` | Toggle window fullscreen |

---

## Disclaimer & License

MV Stage is a general-purpose multi-view browser and media client. It includes **no** pre-configured addons, feeds, playlists, or media content. Users are solely responsible for ensuring they have the legal right to access any URLs, services, or endpoints they connect to MV Stage.

MV Stage binary distributions are proprietary software (**All Rights Reserved**; see [LICENSE](./LICENSE)). Third-party open-source components bundled with MV Stage (including Chromium, Electron, `hls.js`, `ws`, and `electron-updater`) are licensed under their respective open-source licenses; full notices are included in `THIRD-PARTY-LICENSES.txt` with every release.
