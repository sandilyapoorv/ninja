<p align="center">
  <img src="docs/brand/ninja-logo.svg" width="128" height="128" alt="Ninja Logo" />
</p>

<h1 align="center">Ninja — Android-Native AI IDE</h1>

<p align="center">
  A calm, light-mode-only (<strong>Washi &amp; Vermilion</strong> + Liquid Glass) Android-native AI coding IDE inspired by Claude Code, Codex, and Antigravity.
</p>

<p align="center">
  <a href="https://github.com/sandilyapoorv/ninja/releases/tag/v1.0.0"><strong>Release v1.0.0</strong></a> ·
  <a href="https://github.com/sandilyapoorv/ninja/releases/download/v1.0.0/app-debug.apk"><strong>Download APK</strong></a> ·
  <a href="tiers.json"><strong>Live Model Lineup (tiers.json)</strong></a> ·
  <a href="docs/brand/ninja-logo-mark.svg"><strong>Logo Mark</strong></a>
</p>

---

## Why I Started Ninja

> *"Why does making a project still require a laptop, when our phones are capable too?"*

After tinkering with **Claude Code**, **Codex**, and **Antigravity**, I kept wondering why real agentic software building still required opening a laptop or provisioning a remote cloud IDE. Modern phones already have the compute to inspect repositories, edit code, run `git`, and execute shell commands — what was missing was an Android-native coding workspace built cleanly for mobile hands and focus.

So I created **Ninja** (`dev.ninja.ide`):
- **No cloud lock-in or remote VM fees** — everything runs on your phone.
- **No raw model clutter** — bring your own free/paid API keys once, then slide cleanly between **`Low · Mid · High · UltraCode`**.
- **Real workspace files + Linux sandbox** — edit folders directly on Android storage or inside the sandboxed app workspace with an embedded Alpine Linux (`aarch64`) + `PRoot` environment.

---

## Download & Install (`v1.0.0`)

- **Latest Release:** [**Ninja v1.0.0 — First Public Release**](https://github.com/sandilyapoorv/ninja/releases/tag/v1.0.0)
- **APK Asset:** [`app-debug.apk`](app-debug.apk) (`33,383,355` bytes · `arm64-v8a`)
- **Minimum Android:** Android 8.0+ (`minSdk = 26`, `arm64-v8a`; uses `targetSdk = 28` for sideloaded `PRoot` W^X execution compatibility)
- **SHA-256:** `42883c1be93539ac2f66d56a00e1cf8a1d5c850983cc03f3fb494d725e29c096`

### Sideloading Steps
1. Download [`app-debug.apk`](https://github.com/sandilyapoorv/ninja/releases/download/v1.0.0/app-debug.apk) from the [`v1.0.0` release](https://github.com/sandilyapoorv/ninja/releases/tag/v1.0.0) (or directly via [`app-debug.apk`](app-debug.apk)).
2. Enable **Install unknown apps** if prompted by Android and install the APK.
3. Launch **Ninja**, view the 3-beat origin story, and walk through the 3-step setup (Storage/Sandbox -> BYOK API Key -> Create/Open Project).

---

## Full Feature List

### 1. "Washi & Vermilion" + Apple Liquid Glass UI
- **Editorial Light-Mode Design:** Warm washi paper canvas (`#F7F4ED`) with a subtle `2.5%` procedural paper grain texture, Sumi Ink (`#171614`) typography, and Vermilion (`#C8372D`) focal accents.
- **Liquid Glass Surfaces:** Translucent glass pills, navigation controls, and composer surfaces powered by `RenderEffect` blur / AGSL shader refraction on Android 12+ with a clean frosted translucent fallback on API 26–30.

### 2. First-Launch Origin Story & 3-Step Setup Wizard
- **4-Beat Origin Story:** Portal logo zoom transitioning into the 3 origin beats (replayable anytime from **Drawer -> Replay Intro Story**).
- **Step 1 — Workspace & Embedded Linux Sandbox:**
  - Grant **All Files Access** (`MANAGE_EXTERNAL_STORAGE`) to work directly on existing folders across device storage, or choose **Use App Sandbox Only** (zero storage permission needed).
  - Automatically extracts and verifies the bundled **Alpine Linux (`aarch64`) + `PRoot`** environment (`git`, `bash`, and `curl`).
- **Step 2 — Guided BYOK Key Vault:**
  - Connect keys for **Google Gemini**, **OpenRouter**, **Groq**, and opt-in **NVIDIA NIM (Experimental)** with built-in **"How to get a key"** step-by-step instructions and direct portal links, live key verification, or `Do this later`.
- **Step 3 — First Project:**
  - Start immediately with **`+ New Project`** (with optional `git init`) or **`Open Folder`** via Android's folder picker.

### 3. Calm Liquid Glass Composer
- **4-Stop Magnetic Sticky Thinking Slider (`Low · Mid · High · UltraCode`):** Tap the thinking pill to expand it rightward into a tactile 4-stop magnetic slider scaling speed vs. deep reasoning budget without exposing raw model IDs.
- **Enlarged Blurred Mode Popup (`Ask · Auto · Plan`):** Tap the mode pill to blur the workspace background behind an enlarged selector popup:
  - **`Ask`** — Confirm file writes, edits, deletions, and `bash` commands inline with unified diff previews before execution.
  - **`Auto`** — Auto-apply file edits inside your project workspace while still asking before `bash` shell commands.
  - **`Plan`** — Strictly read-only repository exploration (`read_file`, `list_files`, `grep_search`).
- **Mobile Ergonomics:** Edge-to-edge IME keyboard animations, smart auto-scroll with floating `↓` jump button, auto-dismissing software keyboard when opening sheets/drawers, per-session draft preservation, starter prompt suggestions, haptic feedback, and one-tap copy controls.

### 4. Independent Concurrent Chats & Background Persistence
- **True Multi-Session Concurrency:** Create multiple chats via **New Chat** in the **Project Drawer** or switch across projects at any time — every session maintains its own independent background loop, streaming state, approval prompt, and draft input without blocking other chats.
- **Background Service & Badges:** Active agent runs execute inside `AgentForegroundService` with live Room database persistence, plus inline **`Running`** and **`Approve`** status pills per session in the drawer.

### 5. Claude Code-Style Agent Tools & Embedded Linux Sandbox
- **7 Built-In Tools:** `read_file`, `write_file`, `edit_file`, `delete_file`, `list_files`, `grep_search`, and `bash`.
- **Strict Path Guard:** Canonicalizes every path, maps `/workspace` paths safely to the active project root, and blocks symlink or directory traversal escapes outside the project boundary.
- **Self-Contained `PRoot` + Alpine Linux (`aarch64`):** Packaged with `libproot.so`, `libproot-loader.so`, `libtalloc.so`, `libandroid-shmem.so`, and `alpine-minirootfs-aarch64.tgz` so shell and `git` commands execute natively against `/workspace` on-device.
- **Collapsible Tool Cards, Diffs & File Preview:** Live bash output streaming, botanical-green/vermilion unified diffs (`+`/`-`), and tap-to-open **File Preview** sheets with line numbers and one-tap copy.

### 6. Hardware-Encrypted BYOK Vault & Auto-Rotation Engine
- **Android Keystore (`AES/GCM/NoPadding`):** Keys stay encrypted locally on device (`allowBackup="false"`) and are never transmitted anywhere except your selected AI provider.
- **Native Gemini & OpenAI-Compatible Adapters:**
  - **Google Gemini:** Native `generateContent` / `streamGenerateContent` support including Gemini 3 / 4 `thinkingLevel` settings and `thoughtSignature` persistence across multi-step tool calls.
  - **OpenRouter, Groq & Experimental NVIDIA NIM:** OpenAI-compatible SSE streaming with split-delta tool-call assembly and safe JSON parse error recovery.
- **Silent Cooldown & Failover:** Add multiple keys per provider. HTTP `429` rate limits, `503` outages, or unavailable `(key, model)` endpoints trigger timed cooldowns and automatic failover to the next ready key/provider while preserving full session context.

---

## Live Model Lineup (`tiers.json`)

Ninja syncs [`tiers.json`](tiers.json) from `https://raw.githubusercontent.com/sandilyapoorv/ninja/main/tiers.json` on startup (and via **Key Vault -> Update Tiers**), safely falling back to the APK-bundled manifest when offline:
- **`tiers` (`LOW`, `MID`, `HIGH`, `ULTRACODE`):** Enable/disable or reprioritize models across **Google Gemini**, **OpenRouter**, **Groq**, and **NVIDIA NIM** remotely without pushing a new APK.
- **`heldBack`:** Records retired, restricted, or paid-tier models alongside recommended free-tier replacements — inspectable live inside **Key Vault -> GitHub Model Lineup**.

---

## Repository Contents

| Path | Description |
| :--- | :--- |
| [`app-debug.apk`](app-debug.apk) | Prebuilt Android APK (`arm64-v8a`, debug-signed for sideloading) |
| [`tiers.json`](tiers.json) | Live v2 tier routing manifest & held-back model list |
| [`README.md`](README.md) | Origin story, full feature guide, install steps, and release info |
| [`docs/brand/ninja-logo.svg`](docs/brand/ninja-logo.svg) | Ninja SVG logo on Washi Ivory badge |
| [`docs/brand/ninja-logo-mark.svg`](docs/brand/ninja-logo-mark.svg) | Transparent Ninja vector emblem |

> **Note:** Source code is intentionally excluded from this public repository; this repository hosts the public APK releases, live `tiers.json` model manifest, documentation, and brand assets.
