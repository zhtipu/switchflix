<div align="center">
<img width="480" height="240" alt="header" src="https://github.com/user-attachments/assets/21d5a8af-10b7-4be3-97bf-186759f26a1b" />

  <p><strong>A cinema-grade media &amp; music player for Nintendo Switch</strong></p>

  <p>
    <img src="https://img.shields.io/badge/Platform-Nintendo%20Switch-E50914?style=flat-square&logo=nintendoswitch&logoColor=white" alt="Nintendo Switch">
    <img src="https://img.shields.io/badge/Version-v1.8.32-18181B?style=flat-square" alt="Version">
    <img src="https://img.shields.io/badge/License-Apache--2.0-2563EB?style=flat-square" alt="License">
    <a href="https://github.com/zhtipu/switchflix/releases/latest"><img src="https://img.shields.io/badge/Release-Download-10B981?style=flat-square" alt="Latest Release"></a>
    <a href="https://github.com/zhtipu/switchflix/issues"><img src="https://img.shields.io/badge/Issues-Report%20Bug-F59E0B?style=flat-square" alt="Issues"></a>
  </p>

  <p>
    <a href="#features">Features</a> •
    <a href="#installation">Installation</a> •
    <a href="#adding-servers">Adding Servers</a> •
    <a href="#controls">Controls</a> •
    <a href="#subtitles">Subtitles</a> •
    <a href="#troubleshooting">Troubleshooting</a>
  </p>
</div>

---

**SwitchFlix** is a Nintendo Switch homebrew media player for streaming movies, TV series, and music from your own servers and local storage. Built on Borealis and mpv, it combines a dark TV-first interface with fast controller navigation, unified search, resume tracking, and background audio playback.

---

## Features

- ![UI](https://img.shields.io/badge/Interface-Dark%20TV%20UI-E50914?style=flat-square) Collapsible navigation rail, full-bleed hero showcase, focus-zoom poster cards, smooth animations, and custom UI sound effects.
- ![Home](https://img.shields.io/badge/Catalog-Home%20%26%20My%20List-7C3AED?style=flat-square) Unified Home across all connected servers, persistent **Continue Watching** with progress bars, and personal **My List** bookmarking.
- ![Details](https://img.shields.io/badge/Metadata-Cast%20%26%20Episodes-2563EB?style=flat-square) Rich title screens with backdrops, ratings, runtime, genres, cast portraits, scene stills, inline season chips, and episode thumbnails.
- ![Sources](https://img.shields.io/badge/Sources-Multi--Protocol-0EA5E9?style=flat-square) Supports **Emby / Jellyfin**, **Stremio Addons** (`manifest.json`: catalogs, metadata, HTTP/HLS/Debrid &amp; built-in RAM-only P2P BitTorrent streams with stream picker &amp; `bingeGroup`, and subtitle addons), **Movie Hubs &amp; Flix portals** (profile-driven), **HTTP/HTTPS directory indexes** (h5ai, Apache, nginx), **WebDAV**, **FTP/SFTP**, and **Local/USB Storage** with file management.
- ![Music](https://img.shields.io/badge/Music-Background%20Play-EC4899?style=flat-square) Built-in music player with cover art, playlists, background playback while browsing, and a floating mini-player pill.
- ![Subtitles](https://img.shields.io/badge/Subtitles-Online%20%26%20Local-10B981?style=flat-square) Embedded, sidecar, server, and automatic online subtitle downloads (**SubDL** &amp; **OpenSubtitles**) with local caching.
- ![Switch](https://img.shields.io/badge/Switch-Optimized-F59E0B?style=flat-square) Hardware decoding, stereo audio default, 30/60 FPS cap, idle power-saver mode, scheduled cover-art cache cleanup, and in-app updates from the **About** tab.

### New in v1.8.32

- ![Stremio](https://img.shields.io/badge/Stremio-Full%20Addons-E50914?style=flat-square) Full **Stremio Addon Protocol** support (`manifest.json` / `stremio://`): catalogs, metadata, subtitle addons (such as OpenSubtitles v3), parallel stream resolution across enabled addons, stream picker with per-series `bingeGroup` episode matching, and automatic Cinemeta fallback for stream-only addons.
- ![P2P](https://img.shields.io/badge/P2P-Built--In%20BitTorrent-7C3AED?style=flat-square) Native **RAM-only sequential BitTorrent streaming** built directly into SwitchFlix (no Debrid required, zero SD card wear, fast byte-range seeking, seeder counts at the start of every stream title, and live peer/speed stats in the player HUD).
- ![Streaming](https://img.shields.io/badge/Player-HLS%20Quality%20%26%20Failover-10B981?style=flat-square) In-player HLS quality selector, automatic step-down on slow servers, automatic failover across backup links, and upgraded **Test Lab** diagnostics.
- ![Setup](https://img.shields.io/badge/UI-Full--Screen%20Source%20Setup-0EA5E9?style=flat-square) Redesigned full-screen **Add / Edit Source** screen with live setup guides, icons, capability badges, and smooth transitions.
- ![Server Files](https://img.shields.io/badge/Server%20Files-Presets%20%26%20Portals-F59E0B?style=flat-square) Expanded `.json` server file support for Movie Hubs, Flix portals, Emby / Jellyfin, WebDAV, FTP / SFTP, and HTTP file indexes. Download ready-to-use server file presets at [switchflix-nx.blogspot.com/p/server-files.html](https://switchflix-nx.blogspot.com/p/server-files.html).

---
<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/c1b8497f-a0dd-4906-963b-adc513032bbb" />
<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/9cf5da72-3eb8-48c1-b38f-56bd078fe2bf" />
<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/0c76001c-9953-4073-ba3e-f906d80dad02" />
<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/048705b3-49b6-4229-aeb6-5ffb5c872e4d" />

---

## Installation

### Homebrew `.nro` (Recommended)
1. Download `SwitchFlix.nro` from the [Releases](https://github.com/zhtipu/switchflix/releases/latest) page.
2. Copy it to `/switch/SwitchFlix/SwitchFlix.nro` on your SD card.
3. Launch from the Homebrew Menu using **Title Takeover** (hold **R** while launching any game) so the app has full memory. Do not launch from the Album applet.

### Standalone Home Screen NSP
1. Download `SwitchFlix.nsp` from the [Releases](https://github.com/zhtipu/switchflix/releases/latest) page.
2. Install it on your Switch with your usual NSP installer, then open SwitchFlix from the HOME Menu.

The app is inside the NSP. On first launch it copies/updates `/switch/SwitchFlix/SwitchFlix.nro`, so in-app updates, settings, and servers are shared with the `.nro` version.

Prefer to build it yourself? Use [NX Porting Kit](https://github.com/zhtipu/nx-porting-kit) on Windows: **Apps** → **SwitchFlix** → **Build NSP** (requires your own `prod.keys`).

---

## Adding Servers

### Server File Import (`.json`)
Drop any SwitchFlix server file (`.json`) into:

```text
/switch/SwitchFlix/servers/
```

Ready-to-use server file presets are available at [SwitchFlix Server Files](https://switchflix-nx.blogspot.com/p/server-files.html).

> [!IMPORTANT]
> **Server files are no longer distributed on GitHub.** Please download all server files and presets from [switchflix-nx.blogspot.com/p/server-files.html](https://switchflix-nx.blogspot.com/p/server-files.html).

Launch SwitchFlix (or open **Settings → Sources → Load servers from SD card**). Servers and any embedded site profiles are imported automatically and added to the sidebar. Imported files are renamed to `.json.done`.

### Manual Configuration
Go to **Settings → Sources → Add a source** and enter your server details:

| Source Type | URL Scheme | Notes |
| --- | --- | --- |
| **Emby / Jellyfin** | `emby://host:8096/` · `embys://host:443/` | Username &amp; password optional depending on server |
| **Stremio Addon** | `https://.../manifest.json` · `stremio://...` | Catalog, Meta, HTTP/HLS/Debrid &amp; native RAM-only P2P BitTorrent streams, and Subtitle addons |
| **Movie Hub** | `hub://host/` · `hubs://host/` | Uses built-in or `/switch/SwitchFlix/profiles/` JSON profiles |
| **Flix Site** | `flix://host:80/` | Movies &amp; TV series portals |
| **File Index** | `http://host/path/` · `https://host/path/` | Apache, nginx, h5ai folder listings |
| **WebDAV** | `webdav://` · `webdavs://` | Supports Basic Auth |
| **FTP / SFTP** | `ftp://` · `sftp://` | Credentials handled automatically |

Select any saved server in **Settings → Sources** to edit it, turn it off or remove it. A server that is off keeps its settings and watch history, and everything is back when you turn it on again.

---

## Controls

<details open>
<summary><strong>Browsing &amp; Navigation</strong></summary>

| Button | Action |
| --- | --- |
| **A** | Select / Open title |
| **Hold A** | On a Continue Watching card or the Resume button: remove it from the row or reset its progress (touch: hold a finger on it) |
| **Hold X** | On a movie or series page: choose another server for this title (touch: press "Change server" in the corner) |
| **B** | Go back / Focus sidebar rail |
| **D-Pad / Left Stick** | Navigate rows, cards, and menus |
| **+** | Open Search from anywhere |
| **-** | Refresh current catalog |
| **X** | Filters &amp; Sort (in Browse) |
| **L / R** | Switch Settings tabs |

</details>

<details>
<summary><strong>Video Player</strong></summary>

| Button | Action |
| --- | --- |
| **A** | Play / Pause |
| **B** | Exit player |
| **L / R** | Seek backward / forward (hold to go faster) |
| **ZL / ZR** | Volume down / up |
| **Hold -** | Reset volume to 100 |
| **X** | Player settings |
| **Y** | Show / Hide playback controls |
| **D-Pad** | Move across the playback controls |
| **Press Left Stick** | Playback speed |
| **Touch and hold the screen** | 2x speed while held |
| **+** | Play the next episode (while the Next Episode card shows) |
| **-** | Hide the Next Episode card |

</details>

<details>
<summary><strong>Music Player &amp; Background Pill</strong></summary>

| Button | Action |
| --- | --- |
| **A** | Play selected track |
| **L / R** | Previous / Next track |
| **ZL / ZR** | Seek -10s / +10s |
| **Y** | Play / Pause (works anywhere while BG Play is active) |
| **Hold Y** | Collapse / Expand floating music pill |
| **X** | Add to playlist (in Player) / Return to Player (while browsing) |
| **Hold X** | Stop background music and dismiss pill |
| **+** | Show Music Player controls |

</details>

<details>
<summary><strong>File Servers &amp; Local Storage</strong></summary>

| Button | Action |
| --- | --- |
| **A** | Open folder / Play file / Read or edit a text file |
| **B** | Up one folder / Back |
| **X** | File actions (Rename, Copy, Move, Delete, Paste, New text file, Show progress) |
| **-** | Switch between folder cards (or movie posters on a file server) and list |
| **+** | Search current directory |

**In a text file (local storage only):** **A** edits the selected line, **X** new, duplicate or delete line and find, **Y** undoes, **+** saves, **L / R** turn the page, **B** goes back and asks when something is not saved.

**Copy, move and delete** show their progress with Pause, Cancel and Hide. Hidden, the work goes on; more jobs wait in a queue.

</details>

---

## Subtitles

- Automatic online subtitle downloads default to **English** and can be configured in **Settings → Subtitles**.
- To enable online providers, place your plain-text API key in:
  - `/switch/SwitchFlix/api/subdl.txt` (SubDL)
  - OpenSubtitles key files (see examples in the release archive)
- Local subtitle files can be loaded anytime via the in-player **X** menu.

## SD Card Layout

| Path | Description |
| --- | --- |
| `/switch/SwitchFlix/SwitchFlix.nro` | Application binary |
| `/switch/SwitchFlix/servers/` | `.json` server files for auto-import |
| `/switch/SwitchFlix/profiles/` | Custom site profile overrides |
| `/switch/SwitchFlix/api/` | Subtitle provider API keys |
| `/switch/SwitchFlix/subtitles/` | Cached subtitle files |
| `/switch/SwitchFlix/Music/` | Default music folder |
| `/switch/SwitchFlix/switchflix.log` | Latest log (`switchflix.prev.log` for previous run) |

---

## Troubleshooting

- **App closes or runs out of memory:** Launch via **Title Takeover** (hold **R** on a game), not the Album applet.
- **No audio during playback:** Press **X** in the player to check the audio track, and keep **Settings → Playback → Audio output** set to **Stereo (recommended)**.
- **Stale cover art or large cache:** Clear caches or configure automatic cleanup under **Settings → App &amp; Data → Cover Art &amp; Media Cache**.
- **Server stopped loading:** Verify the server in **Settings → Sources** or import an updated `.json` server file.
- **Bug reports:** Open an issue on [GitHub Issues](https://github.com/zhtipu/switchflix/issues) and attach `switchflix.log`, `switchflix.prev.log`, and the latest crash report from `/atmosphere/crash_reports/` if available.

---

## Credits &amp; License

Based on [Switchfin](https://github.com/dragonflylee/switchfin) by dragonflylee. Licensed under the [Apache-2.0](LICENSE) license.

> SwitchFlix is a media player for servers and storage that you own or have legal access to. It does not host or provide any content.
