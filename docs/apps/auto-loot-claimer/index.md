# Auto Loot & Drops Claimer Suite

The **Auto Loot & Drops Claimer Suite** (`auto-loot-claimer` / `dropsClaim`) is an ultra-lightweight, zero-telemetry daemon suite engineered to claim free promotional PC games, in-game rewards, and live stream drops across major gaming distribution platforms with zero manual intervention.

---

## 1. Multi-Platform Coverage Matrix

| Platform | Claimed Assets | Automation Mechanism | Overhead / Footprint |
| :--- | :--- | :--- | :--- |
| **Epic Games Store** | Weekly free titles (100% claim rate) | Headless API requests with session cookie | Runs weekly via cron timer |
| **Amazon Prime Gaming** | Monthly PC games, codes, in-game bundles | Headless OAuth session claiming | Runs monthly via cron timer |
| **Twitch Drops** | Streamless background reward mining | Streamless WebSocket mining (auth token) | Continuous lightweight loop (~15MB RAM) |
| **GOG.com** | DRM-free promotional giveaways | Headless giveaway claim endpoints | Triggered on promotional announcement |
| **Discord Quests** | Discord desktop app game rewards & avatars | Local Windows Node.js automation daemon | Runs as background Windows startup task |

---

## 2. Zero-Telemetry & Security Architecture

Handling gaming account credentials demands strict privacy and egress enforcement:

```mermaid
flowchart TD
    subgraph ClaimerNode["Isolated Alpine / Debian LXC Container"]
        Daemon["Auto Loot Claimer Daemon"]
        Audit["scripts/audit_network.py (Pre-Flight Egress Verification)"]
        Firewall["iptables Egress Whitelist (scripts/firewall_lockdown.sh)"]
        
        Daemon --> Audit
        Audit --> Firewall
    end

    subgraph AuthorizedEndpoints["Strict Whitelist Destinations Only"]
        EPIC["https://*.epicgames.com"]
        TWITCH["https://*.twitch.tv / wss://*.twitch.tv"]
        AMAZON["https://*.amazon.com"]
        GOG["https://*.gog.com"]
        DISCORD["https://discord.com/api/webhooks/... (Optional Alert)"]
    end

    subgraph Blocked["All Other Internet Traffic"]
        AdTrackers["Google Analytics / Mixpanel / Sentry (DROPPED)"]
    end

    Firewall -->|Permitted HTTPS| AuthorizedEndpoints
    Firewall -->|Immediate RST/DROP| Blocked
```

- **Zero Third-Party Beacons**: Audited to ensure zero calls to analytics, telemetry, or crash reporters.
- **No Password for Twitch**: Uses existing browser session `auth-token` cookies. Passwords are never submitted or stored.
- **Hardened Egress Rules**: Built-in firewall script locks outbound traffic to the four official game platforms.

---

## 3. Alpine Linux LXC Resource Benchmark

Engineered specifically for low-overhead homelab hypervisors, the native Alpine deployment uses an **OpenRC** service and cron:

| Metric | Native Alpine Linux LXC | Native Debian 12 LXC | Docker Container in LXC |
| :--- | :--- | :--- | :--- |
| **Idle RAM Usage** | **~15 - 20 MB** | ~40 - 60 MB | ~140 - 200 MB |
| **Idle CPU Utilization** | **0.0% - 0.1%** | 0.0% - 0.2% | ~0.5% |
| **Disk Storage Footprint**| **~150 MB** | ~1.2 GB | ~2.5 GB (Docker engine + layers) |
| **Init System** | OpenRC (`/etc/init.d/twitch-drops`) | systemd (`twitch-drops.service`) | Containerized entrypoint |

---

## 4. Windows Discord Quest Automator (`discord-quest-auto`)

On the Windows Workstation Node, a companion Node.js automation script handles **Discord Quests** (streaming/playing games to unlock Nitro badges, game skins, and avatar decorations):

```bash
# Directory: C:\Users\Andre\.gemini\antigravity\scratch\discord-quest-auto
# Run silently on Windows boot via VBS wrapper
wscript.exe run-background.vbs
```

- Intercepts Discord user quest state via local client RPC.
- Emulates required background game activity to progress quest completion timers without launching heavy 3D titles.
- Automatically claims the reward upon timer completion and notifies the user via Discord webhook.

---

## 5. Recent Updates (`dropsClaim` — December 2026)

- **Steam-Aware Auto-Mining Queue:** Prioritizes campaigns matching owned Steam games with ending-soonest ranking, badge deprioritization, non-blocking Steam cache, and a draggable queue list.
- **Hardened Store Claimers & Twitch Mining:** Fixed Prime/GOG/Epic CDP store auto-claimers, native Twitch Inventory tab claiming, stalled player recovery, Chromium startup reload/restart loop fix, and restored Twitch device login.
- **Dashboard & Desktop Ergonomics:** Grid/Compact/List views, native desktop store app launch with web fallback, accurate campaign cover icons/reward thumbnails, Periodic Table branding, and embedded Protutech Hub switcher.
