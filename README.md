<div align="center">
  <br />
  <img width="128px" src="assets/app-icon.png" alt="Neon Music Logo" />
  <h1>Neon Music</h1>
  <p>
    <strong>Ultra-fast, ad-free YouTube Music client with native Rust audio, synced karaoke lyrics, and seamless video playback.</strong><br />
    Powered by <b>Tauri v2</b>, <b>Rust</b>, <b>React 19</b>, and <b>TypeScript</b> across Android, iOS, Windows, macOS, and Linux.
  </p>

  <p>
    <a href="https://github.com/eveyka/Neno-Music-App/releases/tag/v1.2.3">
      <img src="https://img.shields.io/badge/Release-v1.2.3-ff1744?style=for-the-badge&logo=android&logoColor=white" alt="Latest Release v1.2.3" />
    </a>
    <a href="https://github.com/eveyka/Neno-Music-App/releases">
      <img src="https://img.shields.io/badge/Platforms-Android%20%7C%20iOS%20%7C%20Desktop-4f46e5?style=for-the-badge" alt="Supported Platforms" />
    </a>
    <a href="LICENSE">
      <img src="https://img.shields.io/badge/License-Apache%202.0-00e676?style=for-the-badge" alt="Apache 2.0 License" />
    </a>
    <a href="https://github.com/eveyka/Neno-Music-App/stargazers">
      <img src="https://img.shields.io/github/stars/eveyka/Neno-Music-App?style=for-the-badge&color=ff9100&label=Stars" alt="GitHub Stars" />
    </a>
  </p>

  <p>
    <a href="#-downloads--installation"><strong>Download APK (v1.2.3)</strong></a> •
    <a href="#-interface-showcase"><strong>Screenshots</strong></a> •
    <a href="#-whats-new--core-features"><strong>Features</strong></a> •
    <a href="#%EF%B8%8F-architecture--tech-stack"><strong>Architecture</strong></a> •
    <a href="#-building-from-source"><strong>Build Guide</strong></a>
  </p>
</div>

---

## 🎧 Overview

**Neon Music** delivers a sleek, native, distraction-free YouTube Music experience without browser overhead or audio commercials. Unlike heavyweight Electron wrappers or sluggish web tabs, its audio pipeline runs inside a **native Rust core (Rodio & Symphonia)** paired with a fluid 60fps UI — keeping cold launches instant, memory footprint minimal, and background playback rock-solid.

> [!NOTE]
> Neon Music is an independent open-source project and is not affiliated with, authorized, or endorsed by Google or YouTube.

---

## 📸 Interface Showcase

<div align="center">
  <table>
    <tr>
      <td align="center" width="25%">
        <a href="assets/Screenshoots/01_Home_Dashboard.jpg">
          <img src="assets/Screenshoots/01_Home_Dashboard.jpg" alt="Home Dashboard" width="210" />
        </a>
        <br />
        <sub><b>🏠 Home & Made for You</b></sub>
      </td>
      <td align="center" width="25%">
        <a href="assets/Screenshoots/04_NowPlaying_Player.jpg">
          <img src="assets/Screenshoots/04_NowPlaying_Player.jpg" alt="Song Now Playing" width="210" />
        </a>
        <br />
        <sub><b>🎵 Adaptive Now Playing</b></sub>
      </td>
      <td align="center" width="25%">
        <a href="assets/Screenshoots/11_Video_Mode_Player.jpg">
          <img src="assets/Screenshoots/11_Video_Mode_Player.jpg" alt="Music Video Mode" width="210" />
        </a>
        <br />
        <sub><b>🎬 Live Video Mode</b></sub>
      </td>
      <td align="center" width="25%">
        <a href="assets/Screenshoots/12_Synced_Lyrics_Player.jpg">
          <img src="assets/Screenshoots/12_Synced_Lyrics_Player.jpg" alt="Synced Karaoke Lyrics" width="210" />
        </a>
        <br />
        <sub><b>🎤 Real-Time Synced Lyrics</b></sub>
      </td>
    </tr>
  </table>
</div>

<details>
  <summary><strong>🖼️ Explore More Screens — Speed Dial, Up Next Queue, Library, Playlists, Search & Audio Settings</strong></summary>
  <br />
  <div align="center">
    <table>
      <tr>
        <td align="center" width="33%">
          <a href="assets/Screenshoots/02_Home_SpeedDial.jpg">
            <img src="assets/Screenshoots/02_Home_SpeedDial.jpg" alt="Speed Dial" width="220" />
          </a>
          <br />
          <sub><b>⚡ Speed Dial & Quick Picks</b></sub>
        </td>
        <td align="center" width="33%">
          <a href="assets/Screenshoots/05_UpNext_Queue.jpg">
            <img src="assets/Screenshoots/05_UpNext_Queue.jpg" alt="Up Next Queue" width="220" />
          </a>
          <br />
          <sub><b>📑 Interactive Up Next Queue</b></sub>
        </td>
        <td align="center" width="33%">
          <a href="assets/Screenshoots/06_Library_LikedSongs.jpg">
            <img src="assets/Screenshoots/06_Library_LikedSongs.jpg" alt="Liked Songs Library" width="220" />
          </a>
          <br />
          <sub><b>❤️ Library & Liked Songs</b></sub>
        </td>
      </tr>
      <tr>
        <td align="center" width="33%">
          <a href="assets/Screenshoots/07_Playlist_View.jpg">
            <img src="assets/Screenshoots/07_Playlist_View.jpg" alt="Playlist View" width="220" />
          </a>
          <br />
          <sub><b>🎶 High-Contrast Playlist View</b></sub>
        </td>
        <td align="center" width="33%">
          <a href="assets/Screenshoots/08_Search_Discovery.jpg">
            <img src="assets/Screenshoots/08_Search_Discovery.jpg" alt="Search Discovery" width="220" />
          </a>
          <br />
          <sub><b>🔍 Instant Search & Discovery</b></sub>
        </td>
        <td align="center" width="33%">
          <a href="assets/Screenshoots/09_Settings_Audio.jpg">
            <img src="assets/Screenshoots/09_Settings_Audio.jpg" alt="Audio Settings" width="220" />
          </a>
          <br />
          <sub><b>⚙️ Gapless & Audio Settings</b></sub>
        </td>
      </tr>
    </table>
  </div>
</details>

---

## ✨ What's New & Core Features

> [!TIP]
> **v1.2.3 Highlight:** Seamless background playback during Screen-OFF auto-next, real-time 60fps word-level lyrics sync with live controls, and uninterrupted Video-to-Background audio continuation at the exact timestamp.

<table>
  <tr>
    <td valign="top" width="50%">
      <h3>🎬 Song ↔ Video & Background Continuity</h3>
      <ul>
        <li><b>Instant Mode Switching:</b> Toggle cleanly between Song audio and Official Music Video (<code>Song | Video</code>) without losing your place.</li>
        <li><b>Multi-Quality MSE Video:</b> Adaptive fMP4 playback (360p to 1080p) with zero A/V lip-sync drift.</li>
        <li><b>Exact Video-to-Background Handoff:</b> Minimizing the app while watching a video seamlessly hands off the video's own audio stream to Rust at your exact live timestamp.</li>
      </ul>
    </td>
    <td valign="top" width="50%">
      <h3>🎤 60fps Synced Karaoke Lyrics</h3>
      <ul>
        <li><b>Word & Line Progress Sweeps:</b> Smooth sub-tick synchronization with LRC <code>[offset:]</code> tuning and instrumental break indicators.</li>
        <li><b>Interactive In-Player Controls:</b> Live <code>Translate</code> (20+ languages), text size scaling (<code>A- / A+</code>), <code>- Sync +</code> fine-tuning, and <b>Back to current line</b> pill.</li>
        <li><b>Multi-Source & Settings Integration:</b> Configure preferred lyrics provider, font scale, and translation language from Settings → Library.</li>
      </ul>
    </td>
  </tr>
  <tr>
    <td valign="top" width="50%">
      <h3>📱 Screen-OFF Auto-Next & Android Core</h3>
      <ul>
        <li><b>Native Rust Background Queue:</b> Dedicated <code>BackgroundQueueManager</code> takes over when the screen turns off — pre-resolving and auto-advancing radio & queue tracks reliably without battery-exemption prompts.</li>
        <li><b>Lock Screen & Notification Controls:</b> Full track artwork, interactive seekbar, and transport actions via <code>MediaSessionCompat</code>.</li>
        <li><b>Smart Call Auto-Resume:</b> Automatically pauses during phone calls and resumes at the exact second once the call ends.</li>
      </ul>
    </td>
    <td valign="top" width="50%">
      <h3>🎵 High-Fidelity Audio & Library Sync</h3>
      <ul>
        <li><b>YouTube Music Account Sync:</b> Personalized <b>Made for you</b> shelves, <b>Speed dial</b>, Liked Songs, Playlists, and History kept fast with smart caching.</li>
        <li><b>Gapless & Crossfade Engine:</b> Dual standby deck preloading for zero gap between tracks, plus configurable crossfade (0–12s).</li>
        <li><b>Offline Downloads:</b> 1-tap track, album, and playlist downloads with local playback and storage limit management.</li>
      </ul>
    </td>
  </tr>
</table>

---

## 📥 Downloads & Installation

Get the latest **v1.2.3** builds from the **[GitHub Releases Page](https://github.com/eveyka/Neno-Music-App/releases/tag/v1.2.3)**:

| Platform | Package | Size | Notes |
| :--- | :--- | :--- | :--- |
| **Android (ARM64)** | [**`Neno-Music-v1.2.3-arm64-v8a.apk`**](https://github.com/eveyka/Neno-Music-App/releases/download/v1.2.3/Neno-Music-v1.2.3-arm64-v8a.apk) | `11.6 MB` | **Recommended** for all modern Android phones |
| **Android (Universal)** | [**`Neno-Music-v1.2.3-universal.apk`**](https://github.com/eveyka/Neno-Music-App/releases/download/v1.2.3/Neno-Music-v1.2.3-universal.apk) | `36.1 MB` | All-in-one APK for every Android CPU architecture |
| **Android (ARMv7 32-bit)** | [**`Neno-Music-v1.2.3-armeabi-v7a.apk`**](https://github.com/eveyka/Neno-Music-App/releases/download/v1.2.3/Neno-Music-v1.2.3-armeabi-v7a.apk) | `10.2 MB` | Optimized for older 32-bit Android devices |
| **Android (x86_64)** | [**`Neno-Music-v1.2.3-x86_64.apk`**](https://github.com/eveyka/Neno-Music-App/releases/download/v1.2.3/Neno-Music-v1.2.3-x86_64.apk) | `11.2 MB` | Emulators & x86_64 Android tablets / ChromeOS |
| **Desktop & iOS** | [**Browse All Releases**](https://github.com/eveyka/Neno-Music-App/releases) | — | Windows, macOS, Linux, and iOS builds across releases |

> [!IMPORTANT]
> When sideloading an APK on Android, enable **Install unknown apps** for your browser or file manager in Android Settings when prompted.

---

## 🛠️ Architecture & Tech Stack

| Layer | Technologies | Purpose |
| :--- | :--- | :--- |
| **Frontend UI** | React 19 · TypeScript · Vite 7 · Tailwind CSS 4 | Adaptive mobile/desktop UI, 60fps synced lyrics, MSE video stage |
| **Native Core** | Tauri v2 · Rust 2021 · Tokio | Cross-platform shell, IPC media bridge, ranged media buffering |
| **Audio Pipeline** | Rodio · Symphonia · AAudio | Low-CPU hardware-friendly decoding (Opus, AAC, fMP4, FLAC) |
| **Background & System** | `BackgroundQueueManager` · `MediaSessionCompat` | Screen-off auto-next resolution, lock screen controls, call focus recovery |
| **Catalog & Lyrics** | YouTube Music InnerTube · LRCLIB / YTM Lyrics | Home shelves, Speed dial, Radio continuation, multi-source synced lyrics |

---

## 🧑‍💻 Building from Source

### Prerequisites
- **[Node.js](https://nodejs.org/)** v18 or newer
- **[Rust](https://rustup.rs/)** stable toolchain
- **For Android builds:** Android SDK, NDK (27+), and JDK 17+

### Setup & Commands
```bash
# 1. Clone the repository
git clone https://github.com/eveyka/Neno-Music-App.git
cd Neno-Music-App

# 2. Install frontend dependencies
npm install

# 3. Verify TypeScript & automated checks
npm run verify

# 4. Run development mode
npm run dev          # Web / Vite dev server
npm run tauri dev    # Desktop app window

# 5. Build production bundles
npm run tauri build            # Desktop installers
npx tauri android build --apk  # Release Android APKs
```

---

## 🛡️ License

Licensed under the **Apache License, Version 2.0** — see [LICENSE](LICENSE) for complete terms.

<p align="center">
  <sub><b>Neon Music</b> — Built for smooth, uninterrupted listening on every device.</sub>
</p>
