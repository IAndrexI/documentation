# Protutech Engineering Documentation

Welcome to the internal engineering architecture and technical documentation portal for the **Protutech Ecosystem**.

This documentation site provides deep architectural breakdowns, system topologies, component data flows, and code walkthroughs for all self-hosted homelab applications, background daemons, and developer platforms across both the **Proxmox VE Hypervisor** and the dedicated **Windows Workstation Compute Node**.

---

## Ecosystem Architecture & Topology

<img src="assets/system-topology.svg" alt="Protutech Enterprise Homelab Architecture" class="overview-architecture-img" />

```mermaid
graph TD
    User["User / Client (Web, S25 Ultra, Desktop)"] -->|Cloudflare Zero Trust Ingress| CF["Cloudflare Edge Network (*.protutech.vip)"]
    
    subgraph ProxmoxVE["Proxmox VE 9.2.11 Hypervisor Node (192.168.0.2)"]
        CF --> NginxIngress["Reverse Proxy & SSL Gateway"]
        
        subgraph LXC_Core["LXC 100: Core Services"]
            NginxIngress --> Dash["ProtutechDash (Cockpit)"]
            NginxIngress --> Docs["Docs Portal (MkDocs)"]
            NginxIngress --> Portfolio["Portfolio Showcase"]
        end

        subgraph LXC_Gaming["LXC 101 & 106: Gaming Stack"]
            NginxIngress --> CS2["CS2Nades (Vue 3 + Canvas)"]
            NginxIngress --> Pelican["Pelican Game Panel (Wings)"]
            NginxIngress --> MCConv["Minecraft Server Converter"]
        end

        subgraph LXC_Security["LXC 102 & 107: Security & Automation"]
            NginxIngress --> VW["Vaultwarden (Safe)"]
            NginxIngress --> AG["AdGuard Home (DNSfilters)"]
            NginxIngress --> Drops["Auto Loot Claimer (Alpine)"]
            NginxIngress --> SC["SnapStreak Playwright LXC"]
        end

        subgraph LXC_Data["LXC 103 & 108: Storage & Productivity"]
            NginxIngress --> Seafile["Seafile Cloud Drive"]
            NginxIngress --> Navi["Navidrome + Soulseek"]
            NginxIngress --> Habits["Tower of Habits (Grocy API)"]
        end

        subgraph LXC_AI["LXC 104: AI & Vector Memory"]
            NginxIngress --> aiVault["aiVault (OpenWebUI + Mem0)"]
        end
    end

    subgraph GPU_Node["Dedicated Windows Workstation Node (192.168.0.28)"]
        aiVault -->|Low Latency LAN 2.5GbE| Ollama["Ollama CUDA LLM Daemon (:11434)"]
        Dash -->|Custom URI protutech://| Bridge["Local Companion Daemon"]
        
        subgraph ActiveWindowsDaemons["Running Workstation Daemons"]
            ProxDiscord["proxDiscord Telemetry (:8989)"]
            Sunshine["Sunshine Game Streaming (:47984-48010)"]
            Kryptex["KryptexAutoSleep & Win32 Real-Idle Hook"]
            Hermes["Hermes Autonomous Agent (Kanban + WAL)"]
            AnimeAgent["Anime AI Companion (Vision + Live2D)"]
            DesktopHook["Virtual Desktop Blocker (Win+Ctrl+D)"]
        end
        
        ProxDiscord -->|Local Tunnel Routing| CF
        ProxDiscord -->|REST Telemetry Polling| ProxmoxVE
    end
```

---

## Quick Navigation

<div class="grid cards" markdown>

-   **Windows Workstation & Active Daemons**

    ---

    Detailed architecture of the dedicated compute rig: running Ollama LLM, proxDiscord 8989, Sunshine 4K streaming, Kryptex real-idle overlay, and Hermes agent.

    [Explore Workstation Daemons](apps/workstation/overview.md)

-   **Protutech Suite Dashboard**

    ---

    Unified cross-platform Adobe Creative Cloud style launcher, periodic table cockpit, and custom protocol dispatcher.

    [View Architecture](apps/protutechdash/index.md)

-   **CS2 Tactical Stratbook**

    ---

    Real-time interactive tactical whiteboard, <a href="concepts/cubic-bezier-physics.md" class="pt-concept" data-tooltip="Bernstein cubic polynomials calculating ballistic grenade parabolic arcs in 2D space.">vector trajectory physics</a> engine, and lineup sync for Counter-Strike 2.

    [View Breakdown](apps/cs2nades/index.md)

-   **aiVault & Autonomous Agents**

    ---

    Distributed local LLM pipeline routing containerized OpenWebUI to remote workstation GPU compute with <a href="concepts/vector-embeddings-hnsw.md" class="pt-concept" data-tooltip="Hierarchical Navigable Small World graphs for sub-millisecond semantic similarity search.">Qdrant vector memory</a>.

    [View Pipeline](apps/aivault/index.md)

-   **Anime AI Agent Companion**

    ---

    Multi-modal autonomous companion pipeline combining webcam computer vision, Whisper STT, local neural LLM brain, emotion parsing, and VTube Studio Live2D.

    [View AI Companion](apps/anime-ai-agent/index.md)

-   **Tower of Habits: Citadel of Ascension**

    ---

    Self-hosted retro pixel-art RPG productivity platform featuring reverse-task logging, zero HP penalties, Grocy ERP fridge sync, and balance board workouts.

    [View RPG Platform](apps/tower-of-habits/index.md)

-   **Auto Loot & Drops Claimer Suite**

    ---

    Zero-telemetry automated claimer for Epic Games weekly free titles, Prime Gaming, Twitch Drops mining, and Windows Discord quests.

    [View Loot Claimer](apps/auto-loot-claimer/index.md)

-   **SnapStreak Automation Suite**

    ---

    Dual-tier automation ecosystem combining an Android Jetpack Compose app with a headless Playwright Chromium worker in a Debian 12 LXC.

    [View Automation Suite](apps/snapstreak/index.md)

-   **Minecraft Server Converter & PackHub**

    ---

    Automated modpack parser purging 150+ client mods for Aikar-tuned servers, plus PackHub self-hosted packwiz manager with Modrinth/CurseForge 1-click publishing.

    [View Mod Converter](apps/mc-server-converter/index.md) · [View PackHub](apps/services/packhub.md)

-   **ProtuBlox & Workstation Extensions**

    ---

    External Roblox top-bar HUD with macros, OCR code finder, and optional Qwen3-VL AI agent, alongside ProtuPlayer v1.3.5, CSRep + SIH, and Dark Extension.

    [View ProtuBlox](apps/workstation/protublox.md) · [View Extensions](apps/workstation/browser-extensions.md)

-   **NoteScanner & Seafile Sync**

    ---

    Multiplatform document scanner (Galaxy S25 Ultra APK, PWA, Electron) with direct Seafile REST uploads to `seafile.protutech.vip`.

    [View NoteScanner](apps/services/notescanner.md)

-   **Apple-Style Portfolio Showcase**

    ---

    Keynote-style interactive portfolio with Dynamic Island navigation, scroll-expand bento cards, and realistic live application window mockups.

    [View Portfolio](apps/portfolio/index.md)

-   **Security & Envelope Encryption**

    ---

    Double-layer <a href="concepts/envelope-encryption.md" class="pt-concept" data-tooltip="AES-256-GCM authenticated cipher wrapping with PBKDF2 key derivation.">AES-256-GCM envelope encryption</a>, client-side anti-inspection guards, and multi-drive backups.

    [View Security Model](infra/security.md)

-   **Live Cluster & Repository Inventory**

    ---

    Real-time inventory mapping Proxmox LXC containers, active Windows workstation daemons, listening ports, and synchronized GitHub repos.

    [View Live Inventory](infra/proxmox-live-inventory.md)

</div>

---

## Core Technical Specifications

| Metric / Layer | Specification |
| :--- | :--- |
| **Virtualization** | Proxmox VE 9.2.11 bare-metal cluster with <a href="concepts/proxmox-virtualization.md" class="pt-concept" data-tooltip="Linux cgroups v2 and user namespace isolation mapping root UID 0 to unprivileged UID 100000.">unprivileged Debian LXC</a> microservices |
| **Workstation Host** | Windows 11 Pro dual-GPU compute rig (192.168.0.28) linked via 2.5 GbE low-latency LAN |
| **Storage Engine** | Multidrive NVMe & ZFS Pooled Storage with atomic snapshots and cross-container bind mounts (`mp0`) |
| **Remote Ingress** | Cloudflare Argo Zero Trust Tunnels (Zero open public inbound router ports) |
| **Frontend Frameworks** | Vue.js 3, TypeScript, Vite, Vanilla ESNext, Tailwind CSS, Retro Pixel Canvas |
| **Backend Daemons** | Node.js Express 5, Python 3 FastAPI / AsyncIO, Go (Wings), Playwright Headless |
| **Availability Target** | 99.98% cluster uptime with systemd watchdog auto recovery |


---

## Periodic Table Logo Suite (44 Apps)

All 44 Protutech applications (Cloudflare, Localhost, LAN, Desktop, and GitHub) share a unified periodic-table tile identity derived from the ProtutechChat Cloud "P" mark. See the [Periodic Table Logo Suite](apps/protutechdash/periodic-logos.md) for the full element table and regeneration guide.

![Protutech Periodic Table Logo Sheet](assets/elements/_sheet.png)
