# Dedicated Windows Workstation Node Architecture

The **Protutech Windows Workstation Node** (IP `192.168.0.28`) operates as the high-compute, GPU-accelerated client and daemon host in the Protutech ecosystem. Connected to the Proxmox VE 9.2 hypervisor cluster via a dedicated 2.5 GbE low-latency LAN backplane, this machine hosts graphics-intensive workloads, local AI inference, Inter-Process Communication (IPC) telemetry pipelines, and continuous background automations.

---

## 1. System Hardware & Node Role

| Hardware Subsystem | Specification | Role & Workload Distribution |
| :--- | :--- | :--- |
| **Operating System** | Windows 11 Pro 64-bit | Primary workstation, gaming environment, background service host |
| **GPU Subsystem** | High-End NVIDIA GeForce RTX Series (Dual GPU Compute Rig) | AI inference (vLLM, Ollama), 3D graphics, NVENC hardware streaming, Kryptex mining |
| **Local Storage Array** | Multidrive NVMe & SSD Pools (`C:`, `E:`, `X:`, `Y:`, `Z:`) | High IOPS model storage (`Z:\AI\Ai Models`), local project workspaces, multidrive encrypted key backups |
| **Network Backplane** | 2.5 GbE High-Speed LAN (`192.168.0.28`) | Low-latency socket bridge to Proxmox (`192.168.0.2`), Cloudflare Zero Trust egress |
| **Client Devices** | Android Mobile (Andrew's S25 Ultra), Huion Pen Tablet | Multi-device convergence via KDE Connect and USB/Wi-Fi endpoints |

---

## 2. Workstation Process & Network Topology

```mermaid
graph TD
    subgraph WindowsHost["Windows 11 Workstation Node (192.168.0.28)"]
        subgraph AIServices["Local AI & Inference"]
            Ollama["Ollama Daemon (Port 11434)<br/>Qwen, Llama, MoE Models"]
            Hermes["Hermes Autonomous Agent<br/>(Kanban Dispatcher + SQLite WAL)"]
            AnimeAgent["Anime AI Agent<br/>(Vision + Whisper + Live2D VTS)"]
        end

        subgraph BackgroundDaemons["Background Telemetry & Automation"]
            ProxDiscord["proxDiscord Telemetry (Port 8989)<br/>Multi-Screen RPC + Web Dashboard"]
            CFTunnel["Cloudflared Tunnels (Ports 20241/20242)<br/>discordrpc.protutech.vip"]
            KryptexOverlay["Kryptex Sleep Companion<br/>(Win32 Real-Idle Hook + WPF Overlay)"]
            WinDesktop["Virtual Desktop Hook<br/>(Win+Ctrl+D Suppressor)"]
            DiscordQuest["Discord Quest Automator<br/>(Background Rewards Claimer)"]
        end

        subgraph StreamingSync["Streaming & Synchronization"]
            Sunshine["Sunshine Server (Ports 47984-48010)<br/>Low-Latency NVENC Game Streaming"]
            SeafileClient["Seafile Sync Daemon (Port 54786)<br/>Continuous E:\Seafiles Redundancy"]
            KDEConnect["KDE Connect Daemon (Port 1716)<br/>S25 Ultra Clipboard & Notification Sync"]
        end
    end

    subgraph ProxmoxCluster["Proxmox VE Cluster (192.168.0.2)"]
        PVE["Proxmox VE REST API (:8006)"]
        aiVault["aiVault OpenWebUI (CT 104)"]
        SeafileHub["Seafile Storage Hub (CT 103)"]
    end

    subgraph CloudEdge["Cloudflare Zero Trust Edge"]
        CFEdge["Edge Ingress (*.protutech.vip)"]
    end

    %% Inter-connections
    ProxDiscord -->|REST Polling /api2/json| PVE
    CFTunnel -->|Secure Tunnel Protocol| CFEdge
    ProxDiscord -->|Local Tunnel Routing| CFTunnel
    aiVault -->|2.5 GbE LAN High Throughput| Ollama
    SeafileClient -->|Encrypted Block Sync| SeafileHub
    Sunshine -->|Moonlight Protocol UDP| ClientStream["Moonlight Game Clients"]
```

---

## 3. Active Process & Listening Port Inventory

The workstation maintains an array of persistent system services and daemons:

| Port / Protocol | Owning Process | Binary / Execution Path | Function & Ecosystem Link |
| :--- | :--- | :--- | :--- |
| **TCP 11434** | `ollama.exe` | `AppData\Local\Programs\Ollama\ollama.exe` | Local high-speed LLM server serving aiVault (CT 104) and local agents |
| **TCP 8989** | `pythonw.exe` | `E:\Startups\proxDiscord\proxmox_rpc.py` | Multi-screen Discord RPC telemetry engine & local dashboard |
| **TCP 20241 / 20242** | `cloudflared.exe` | `E:\Startups\proxDiscord\bin\cloudflared.exe` | Cloudflare Zero Trust outbound tunnel exposing `discordrpc.protutech.vip` |
| **TCP/UDP 47984-48010** | `sunshine.exe` | `C:\Program Files\Sunshine\sunshine.exe` | NVENC ultra-low-latency game streaming server for remote Moonlight handhelds |
| **TCP 54786** | `seaf-daemon.exe` | `C:\Program Files\Seafile\bin\seaf-daemon.exe` | Continuous bidirectional block-level file sync to `E:\Seafiles\Seafile` |
| **TCP/UDP 1716, 53156** | `kdeconnectd.exe` | `WindowsApps\KDEConnect\kdeconnectd.exe` | Device pairing with Andrew's S25 Ultra (clipboard, SMS, remote control) |
| **TCP 12000-12018** | `kryptex_*` | Kryptex Mining Suite (xmrig, SRBMiner) | Background GPU & CPU compute mining, coordinated by KryptexAutoSleep |
| **TCP 3847** | `node.exe` | `discord-quest-auto` | Windows Discord Quest automator (proxied at `quest.home.protutech.vip`) |
| **TCP 49152** | `node.exe` | `protutechdash` bridge | Unified v3.0 local bridge daemon & Hub cockpit (`dash.home.protutech.vip`) |
| **IPC Pipe** | `KryptexOverlay.ps1` | `E:\AI\KryptexAutoSleep\run-overlay.vbs` | Real-idle mouse/keyboard hook and WPF companion toolbar |
| **IPC Pipe** | `hermes-agent` | `AppData\Local\hermes\hermes-agent` | Nous Hermes autonomous task execution gateway & Kanban scheduler |
| **DWM / SendInput** | `pythonw.exe` | `scratch\roblox-overlay` (`ProtuBlox`) | Top-bar Roblox HUD (codes, macros, anti-AFK, Qwen3-VL AI agent) |
| **Win32 Hook** | `disable_new_desktop` | `AppData\Local\DisableNewDesktop` | Intercepts `Win + Ctrl + D` hotkey to suppress accidental desktop creation |

---

## 4. Hardware Resource Coordination & GPU Scheduling

Because the Windows workstation alternates between active interactive use (CS2 tactical gaming, CAD/3D printing slicing, frontend development) and heavy autonomous compute (vLLM inference, dual GPU mining), resources are dynamically scheduled:

1. **Active Gaming State**:
   - `KryptexAutoSleep` detects user input (>4px mouse deltas and physical keystrokes).
   - Mining daemons are throttled or suspended.
   - Sunshine NVENC streaming or local 240Hz display pipeline takes priority.
   - `proxDiscord` switches display screen to **Game Activity** with Steam/Epic banner detection.

2. **Idle Autonomous State**:
   - `KryptexAutoSleep` timers expire (default 20 minutes of verified inactivity).
   - Monitored displays power down via Win32 DPMS broadcast messages (`SC_MONITORPOWER, 2`).
   - Mining engines engage without thermal or power contention.
   - Local AI models remain resident in VRAM for aiVault and Hermes background task fulfillment.
