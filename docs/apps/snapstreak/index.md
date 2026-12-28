# SnapStreak & Headless Automation Suite

The **SnapStreak Suite** (`SnapStreak` + `snapstreak-server` / `sc_repo`) is a dual-tier mobile and headless browser automation ecosystem designed to schedule tasks, maintain social streaks, and execute web workflows with zero daily manual interaction.

---

## 1. System Topology & Architecture

```mermaid
graph TD
    subgraph MobileClient["Android Client (Andrew's S25 Ultra)"]
        App["SnapStreak Native App (Kotlin + Jetpack Compose)"]
        LocalStore["Local Room / DataStore Configuration"]
        App --> LocalStore
    end

    subgraph ProxmoxLXC["Proxmox VE (Debian 12 Headless LXC)"]
        API["FastAPI Scheduler Gateway (Port 8000)"]
        APScheduler["APScheduler Cron & Interval Engine"]
        Playwright["Playwright Headless Chromium Engine"]
        SessionStore["Encrypted Cookie & Session Store"]
        
        API --> APScheduler
        APScheduler --> Playwright
        Playwright --> SessionStore
    end

    subgraph TargetPlatform["Web Endpoints"]
        SnapchatWeb["Snapchat Web & Messaging Interfaces"]
    end

    App -->|HTTPS / REST API| API
    Playwright -->|Automated User Action Flow| SnapchatWeb
```

---

## 2. Component Breakdown

### 1. Android Client (`SnapStreak`)
- **Framework**: Kotlin, Jetpack Compose, Material 3 design system.
- **Role**: Provides a clean mobile UI to configure target friends, schedule streak maintenance windows, inspect execution logs, and receive push notifications on successful streak deliveries.

### 2. Headless Automation Daemon (`sc_repo` / `snapstreak-server`)
- **Framework**: Python 3.11, FastAPI, Playwright (Chromium headless driver), APScheduler.
- **Deployment**: Debian 12 LXC container on Proxmox VE.
- **Workflow**:
  1. Loads persistent session state (authentication tokens and local storage).
  2. Spawns an isolated headless Chromium browser context.
  3. Simulates human-like mouse movements, delays, and camera captures.
  4. Delivers streak media to specified target handles before daily deadlines.
  5. Clears browser memory and reports delivery status to the API dashboard.

---

## 3. Automated Proxmox LXC Deployment

The container can be provisioned directly within Proxmox using a single shell command:

```bash
# Execute inside Proxmox Host Shell or Debian LXC
curl -fsSL https://raw.githubusercontent.com/IAndrexI/SC/main/install.sh | bash
```

This installer automatically:
- Updates `apt` repositories and installs `python3-pip`, `xvfb`, and Chromium dependencies.
- Sets up Python virtual environment and installs Playwright with system browser binaries.
- Configures `systemd` daemon (`sc-automator.service`) running on boot.

---

## 4. Recent Updates (`v5.4.0` / Android `v1.0.1`)

- **Standalone Android WebView APK (`v1.0.0`–`v1.0.1-android`):** Added dedicated locked-screen scheduler, Snapchat SSO sign-in routing, and spoofed desktop Client Hints.
- **Push Notifications (`v5.4.0`):** Added `ntfy.sh` and Discord webhook push notifications on streak success or failure.
- **Mobile & Headless Login Reliability:** Improved mobile typing focus, backspace forwarding, Clear Field & Send+Enter buttons, and desktop Chrome User-Agent configuration for headless Windows Chromium login.
- **Hub Integration:** Periodic Table favicon and embedded Protutech Hub switcher.
