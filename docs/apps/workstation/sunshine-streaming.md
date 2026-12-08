# Sunshine Low-Latency Game Streaming Server

**Sunshine** is an open-source, self-hosted game stream host for **Moonlight**. Running directly on the Windows Workstation Node, it delivers ultra-low-latency 4K/120Hz or 1080p/240Hz audio and video streaming of desktop games and applications across the local network and remote tunnels.

---

## 1. Streaming Pipeline Architecture

```mermaid
flowchart LR
    subgraph WindowsHost["Windows 11 Workstation (NVENC Host)"]
        Game["Game / App (CS2, Steam, Epic)"] --> DDA["Desktop Duplication API / Hook"]
        DDA --> NVENC["NVIDIA NVENC Hardware Encoder (HEVC / AV1 / H.264)"]
        Audio["Virtual Audio Driver (Steam Streaming / Virtual Cable)"] --> Opus["Opus Low-Latency Audio Encoder"]
        
        NVENC --> RTP["RTP / UDP Packetizer"]
        Opus --> RTP
        RTP --> SunshineDaemon["Sunshine Service (PID: 11412)"]
    end

    subgraph Network["Network Ingress & Transport"]
        SunshineDaemon -->|Port 47990 HTTPS| WebAdmin["Sunshine Web Config UI"]
        SunshineDaemon -->|Port 47984 UDP| StreamVideo["RTP Video Stream"]
        SunshineDaemon -->|Port 47989 UDP| StreamControl["Control / Gamepad Input"]
        SunshineDaemon -->|Port 48010 UDP| StreamAudio["Opus Audio Stream"]
    end

    subgraph Clients["Moonlight Clients"]
        StreamVideo & StreamControl & StreamAudio --> MoonlightPhone["Andrew's S25 Ultra (Moonlight Android)"]
        StreamVideo & StreamControl & StreamAudio --> MoonlightLaptop["Remote Laptops / Handhelds"]
    end
```

---

## 2. Port & Protocol Specifications

| Port | Protocol | Component | Function |
| :--- | :--- | :--- | :--- |
| **`47984`** | UDP | Video Stream | Real-time RTP video payload via NVENC hardware stream |
| **`47989`** | UDP | Control Stream | Sub-millisecond gamepad, keyboard, and mouse packet transmission |
| **`47990`** | TCP (HTTPS) | Web Configuration | Secure administrative web interface for app management and pairing |
| **`48010`** | UDP | Audio Stream | Opus-encoded stereo/surround audio with dynamic packet loss concealment |

---

## 3. GPU Hardware Acceleration & Encoding

- **Hardware Acceleration**: Directly utilizes the workstation's NVIDIA NVENC chips, achieving sub-5ms encoding latency at 1440p and 4K resolutions.
- **Codecs**: Prefers AV1 and HEVC (H.265) for maximum visual fidelity per megabit, falling back to H.264 for legacy decoders.
- **Color Format**: Full 10-bit HDR (High Dynamic Range) passthrough supported on compatible client displays.

---

## 4. Integration with the Protutech Ecosystem

1. **Auto-Sleep Coordination**:
   - `KryptexAutoSleep` is informed when a Moonlight client initiates an active streaming session, preventing DPMS monitor shutdown while remote gaming is underway.
2. **Discord Rich Presence (`proxDiscord`)**:
   - When Sunshine launches game executables (CS2, Minecraft, Steam titles), the game activity hook immediately detects the process and pushes game metadata to Discord RPC.
3. **Audio Routing**:
   - Audio sink automatically switches from desktop speakers to the Sunshine virtual streaming sink, preventing double audio in the room while transmitting crystal-clear 48kHz audio to the client.
