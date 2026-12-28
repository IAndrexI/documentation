# NoteScanner (Document Scanner & Seafile Sync)

**NoteScanner** (`rocketscan-seafile` / `notescanner`) is a multiplatform document scanning application built to capture paper notes and receipts, save them locally, and upload them directly to **Seafile** (`seafile.protutech.vip`) with zero cloud intermediaries.

---

## 1. Platform Support & Recent Updates

- **Android APK (Galaxy S25 Ultra Optimized):** Signed release APK (`3.4 MB`) with safe-area status bar insets, bottom navigation layout, native HTTP CORS handling, local phone gallery saving, simplified export, and built-in APK auto-updater.
- **PWA (Mobile Web):** Installable full-screen Progressive Web App with native camera autofocus and flash/torch control.
- **Desktop (Windows / Linux):** Electron wrapper and web UI with local Seafile client folder auto-detection.
- **Protutech Hub Integration:** Includes Periodic Table favicon and embedded Protutech Hub switcher.

---

## 2. Seafile Integration

- Default destination points directly to `seafile.protutech.vip` library `scannednote`.
- Supports **direct links**, optional Seafile login, and **direct Seafile REST API** uploads with user-defined destination URLs.
- Background upload confirmation with toast notifications and direct **View in Seafile** links.

---

## 3. Deployment (Proxmox VE & Docker)

### Alpine Linux LXC (Recommended)
- **Footprint:** ~20–30 MB RAM idle, < 100 MB disk, < 1s boot.
```sh
apk add --no-cache git
git clone https://github.com/IAndrexI/notescanner.git /tmp/notescanner
chmod +x /tmp/notescanner/proxmox/install-alpine.sh
/tmp/notescanner/proxmox/install-alpine.sh
```

### Docker Compose
```bash
git clone https://github.com/IAndrexI/notescanner.git
cd notescanner
docker compose up -d
```
Runs at `http://<proxmox-ip>:3000` with persistent configuration in `./data`.

- **Repository:** `https://github.com/IAndrexI/notescanner`
- **Local Path:** `C:\Users\Andre\.gemini\antigravity\scratch\rocketscan-seafile`
