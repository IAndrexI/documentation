# proxDiscord & Proxmox RPC Telemetry Pipeline

**proxDiscord** (`E:\Startups\proxDiscord\proxmox_rpc.py`) is an asynchronous telemetry engine and web dashboard engineered to bridge the Proxmox VE 9.2 hypervisor REST API, local PC game detection, cryptocurrency mining stats, and network telemetry with Discord Rich Presence and Cloudflare Zero Trust tunnels.

It streams real-time cluster health, active LXC container states, gaming sessions, and mining performance into Discord status displays, and serves an interactive web dashboard on port **8989** (`https://discordrpc.protutech.vip`).

---

## 1. System Topology & Telemetry Flow

```mermaid
sequenceDiagram
    autonumber
    participant Daemon as proxDiscord Daemon (Python 3 AsyncIO :8989)
    participant PVE as Proxmox VE REST API (/api2/json :8006)
    participant Host as Windows Host Process Inspector (Steam / Epic / Kryptex)
    participant CF as Cloudflared Tunnel (:20241/20242)
    participant IPC as Discord Client IPC Socket (Pipe: discord-ipc-0)
    participant Web as Dashboard UI (discordrpc.protutech.vip)

    loop Telemetry & Screen Rotation Loop (Configurable 6s Cycle)
        Daemon->>PVE: GET /api2/json/nodes/Protutech/status (PVEAPIToken Auth)
        PVE-->>Daemon: Node Telemetry (CPU, RAM, Uptime, ZFS IO, 16 Guests)
        Daemon->>Host: Query Process List (CS2, Minecraft, Steam, Kryptex)
        Host-->>Daemon: Active Game PID / Mining Hashes / Bandwidth Metrics
        
        Note over Daemon: Calculate Active Screen & Render Frame
        
        Daemon->>IPC: Send Framed Binary Packet (Opcode 1: SET_ACTIVITY)
        IPC-->>Daemon: Ack (Frame Status 200)

        Daemon->>CF: Expose Local Port 8989 via Zero Trust Tunnel
        Web->>Daemon: GET /api/stats (3s auto-refresh)
        Daemon-->>Web: Real-time Multi-Screen State JSON
    end
```

---

## 2. Multi-Screen Dynamic Rotation Engine

`proxDiscord` features an 8-screen rotating carousel or manual screen lock (`"active_screen": "rotate"`):

| Screen | Source Data | Details & Metrics Rendered |
| :--- | :--- | :--- |
| **1. Proxmox Overview** | Proxmox VE API (`/nodes/Protutech/status`) | Node status, Uptime, running VMs/LXCs (16 of 16), CPU%, RAM%, ZFS pool |
| **2. Crypto Mining** | Kryptex Local Service (`:8107` / PIDs) | GPU & CPU mined coins (Pearl, Xelis, XMR), worker status, hashrates |
| **3. Game Activity** | Windows Process Table / Steam API | Process detection (CS2, Minecraft, Roblox, Steam, Epic). Multi-game priority |
| **4. Minecraft Server** | Ping to `minecraft.protutech.vip:25565` | Server Online/Offline status, live player counts, latency |
| **5. Internet & Speed** | TCP Ping to `1.1.1.1` & Bandwidth Test | Sub-5ms ping latency, download/upload throughput metrics |
| **6. Steam Profile** | Steam Web API / Local Cache | Steam avatar, profile level, total games owned, inventory badge |
| **7. GitHub Repositories**| GitHub API (`IAndrexI`) | Public repositories created, commits, strictly privacy-enforced stats |
| **8. Free PC Games** | Steam & Epic Games Store Scraper | Currently claimable 100% free PC game giveaways |

---

## 3. Interactive Web Dashboard & Cloudflare Tunnel

Clicking the **`[View All Screens]`** button on Andrew's Discord profile opens the self-contained, responsive dark-mode Web Dashboard:

- **Local Address**: `http://localhost:8989`
- **Cloudflare Edge Address**: `https://discordrpc.protutech.vip/?user=andrex`
- **Zero Trust Ingress**: Handled by bundled `cloudflared.exe` running on background ports `20241` / `20242`.
- **Card Grid**: Renders all 8 mini screens simultaneously with 3-second live auto-refresh.

---

## 4. Discord IPC Wire Protocol Framing

Communication with the local desktop Discord client uses local Inter-Process Communication over named pipes:
- **Windows**: Named Pipe `\\.\pipe\discord-ipc-0`

### Binary Frame Serialization Format

Every message exchanged across the pipe follows an 8-byte header followed by a UTF-8 encoded JSON payload:

```text
+-----------------------+-----------------------+---------------------------------------+
|  Opcode (32-bit uint) |  Length (32-bit uint) |         JSON Payload (UTF-8)          |
|        4 Bytes        |        4 Bytes        |                N Bytes                |
+-----------------------+-----------------------+---------------------------------------+
| 01 00 00 00           | 2A 00 00 00           | {"cmd":"SET_ACTIVITY","args":{...}}  |
+-----------------------+-----------------------+---------------------------------------+
```

```python
import struct
import json

def encode_ipc_frame(opcode: int, payload: dict) -> bytes:
    """Serializes a dictionary payload into Discord IPC binary framing."""
    json_bytes = json.dumps(payload, separators=(',', ':')).encode('utf-8')
    # Little-endian 32-bit unsigned integers: <II
    header = struct.pack('<II', opcode, len(json_bytes))
    return header + json_bytes
```

---

## 5. Configuration Schema (`config.json`)

```json
{
  "discord_client_id": "1548928413337788486",
  "server_label": "Protutech",
  "proxmox_host": "https://192.168.0.2:8006",
  "proxmox_node": "Protutech",
  "proxmox_token_id": "root@pam!discord-rpc",
  "update_interval_seconds": 6,
  "active_screen": "rotate",
  "enable_kryptex_screen": true,
  "enable_game_activity": true,
  "enable_minecraft_screen": true,
  "minecraft_server_address": "minecraft.protutech.vip",
  "enable_speed_screen": true,
  "enable_free_games_screen": true,
  "dashboard_port": 8989,
  "dashboard_domain": "discordrpc.protutech.vip",
  "enable_cloudflare_tunnel": true
}
```

---

## 6. Windows Background Lifecycle

On the Windows Workstation, `proxDiscord` runs silently at boot:
- **Wrapper**: `run-background.vbs` executes `pythonw.exe proxmox_rpc.py` without a console window.
- **Auto-Reconnection**: If Discord is closed or restarted, the daemon enters an exponential backoff retry loop and immediately hooks into the pipe once Discord reopens.
- **Self-Healing**: Automatically reconnects if network drops or Proxmox API tickets need renewal.
