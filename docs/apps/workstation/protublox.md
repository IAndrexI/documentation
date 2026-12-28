# ProtuBlox (Roblox Overlay & AI Agent)

**ProtuBlox** (`robloxExt` / `roblox-overlay`) is a lightweight, frameless Windows desktop HUD that locks flush to the top bar of the Roblox Player client. It provides real-time game detection, active promo code lookup, macro recording, keybind remapping, auto-clicker/anti-AFK tools, and an optional GPU-accelerated vision-language gameplay agent.

---

## 1. Architecture & Safety Model

ProtuBlox operates strictly **outside** the Roblox process — zero DLL injection and zero memory reading:

- **Window Tracking:** Tracks Roblox's visible DWM bounds (~25 FPS, HiDPI-aware) with a 28px bar matching Roblox's `#191A1E` palette. Automatically hides when another app is focused and shrinks into a `ProtuBlox [Open]` mini tab (`F9`).
- **Game Detection:** Tails `%LocalAppData%\Roblox\logs` in real time to extract the active Place/Universe ID and queries the official Roblox Games API.
- **Input Automation:** Uses standard Windows `SendInput` APIs with optional **Roblox-only** background input scope and automatic key-release cleanup on stop.
- **Auto-Launch & Auto-Close Daemon:** `bloxbar/roblox_launcher_daemon.py` uses PID tracking to launch ProtuBlox when Roblox Player starts and cleanly exits after a 6-second grace period once Roblox closes (surviving server hops).

---

## 2. Core Modules

| Module | Capabilities |
| :--- | :--- |
| **Codes Finder (`Codes`)** | Searches official game descriptions and top Roblox code guides in parallel, filtering expired sections. Supports one-click copy, OCR+OpenCV TextBox/Redeem auto-fill detection, Unicode auto-type, manual search, and persistent Used checkmark tracking. |
| **Macro Recorder (`Macro`)** | Records keyboard and mouse sequences (optional movement tracking), playback speed (`0.25x–5.0x`), finite/infinite loops, and randomized interval ranges (anti-bot jitter). |
| **Keybind Remapper (`Keybinds`)** | Remaps keyboard keys and mouse side buttons (`Mouse X1`, `Mouse X2`, `Mouse Middle`) to target keys, saved macros, Auto-Clicker, Anti-AFK, or Menu Toggle. |
| **Auto-Clicker & Anti-AFK** | High-speed clicker/keyer (down to `1ms`, randomized jitter intervals, Left/Right button) plus `Space Jump` or `W/S Micro Nudge` anti-AFK pulses to prevent 20-minute idle kicks. |
| **Optional GPU AI Agent (`AI`)** | Strict opt-in `Allow GPU Usage` toggle. Runs `Qwen/Qwen3-VL-8B-Instruct` (4-bit NF4 CUDA, ~6.5 GB VRAM) alongside `Qwen3-VL-4B` and `Qwen2.5-VL-7B`, plus custom models and a fast 30 FPS local policy / CPU fallback. Records `768x432` frame + input timelines for goal strategy analysis, live goal-seeking actions, instant **Free VRAM**, and `F8` emergency stop. |

---

## 3. Default Hotkeys & Repository

| Hotkey | Action |
| :--- | :--- |
| `F9` | Expand / Collapse overlay menu |
| `F8` | Emergency Stop All (macros, recording, auto-clicker, AI agent) |
| `F6` | Toggle Auto-Clicker |

- **Repository:** `https://github.com/IAndrexI/robloxExt`
- **Local Path:** `C:\Users\Andre\.gemini\antigravity\scratch\roblox-overlay`
- **Launchers:** `run.bat` (auto-creates `.venv` and installs dependencies), `install_gpu.bat` (CUDA setup for AI Agent)
