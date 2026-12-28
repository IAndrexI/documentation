# PackHub (Self-Hosted Modpack Manager)

**PackHub** (`mcpackconvert`) is a self-hosted Minecraft modpack manager inspired by **packwiz**. It unifies **Modrinth** and **CurseForge** mod discovery, dependency resolution, update checking, 1-click release publishing, and **Prism Launcher** integration in a single web dashboard and CLI.

---

## 1. Key Capabilities

1. **100% Packwiz TOML Compatible:** Reads and writes human-readable `pack.toml`, `index.toml`, and `.pw.toml` files with SHA-256/SHA-1 checksum validation — zero database required.
2. **Dual-Platform Search & Updates:** Search **Modrinth** and **CurseForge** simultaneously, filter by Minecraft version, loader (Fabric, Forge, NeoForge, Quilt), and side (client/server/both). Automatically resolves required dependencies (e.g., Fabric API, Architectury) and checks for mod updates across both APIs.
3. **1-Click Auto-Push Releases:** Publishes releases directly to **Modrinth (`.mrpack`)** and **CurseForge (`manifest.json`)** in one click with saved API tokens, release titles, changelogs, release channels (Release/Beta/Alpha), and live links to published versions.
4. **Prism Launcher Integration:**
   - Download ready-to-play Prism instance `.zip` (`mmc-pack.json` + `instance.cfg`).
   - 1-click direct deploy into the local Prism Launcher `instances/` folder.
   - Export Modrinth `.mrpack` archives.
   - Live auto-sync URL hosted by PackHub's built-in HTTP server.
5. **Ergonomics & Branding:** Automatic port collision detection with fallback, auto-launch browser on startup, global pack resolution in CLI export commands, Periodic Table favicon, and embedded Protutech Hub switcher.

---

## 2. Quick Start

```bash
cd C:\Users\Andre\.gemini\antigravity\scratch\packhub
npm install
npm start
# Or double-click start-server.bat on Windows
```
Default web dashboard URL: `http://localhost:8080`.

- **Repository:** `https://github.com/IAndrexI/mcpackconvert`
- **Local Path:** `C:\Users\Andre\.gemini\antigravity\scratch\packhub`
