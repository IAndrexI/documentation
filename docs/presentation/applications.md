# Software Applications Presentation Deck

This slide deck breaks down the user-facing software applications in the Protutech suite, covering architecture, state management, and real-time engines.

> **Presentation Controls**: Use **Left / Right Arrow** keys or **Previous / Next** buttons to step through slides. Press **F** to toggle fullscreen mode.

---

<div class="pt-presentation-deck" markdown="1">

<div class="pt-slide" data-title="Protutech Suite Dashboard" markdown="1">

## Slide 1: Protutech Suite Launcher & Cockpit

A high-density web cockpit inspired by pro desktop suites, providing unified access to homelab services and native software.

```mermaid
graph TD
    Client["Browser Client"] --> Guard["Security Guard (Anti Tamper)"]
    Guard --> Core["Launcher Controller (src/app.js)"]
    
    Core --> Web["Direct Web Routing (New Tabs)"]
    Core --> Embed["Sandboxed Modals (embed/demo-app.html)"]
    Core --> Bridge["Windows Protocol Bridge (protutech://)"]
    Bridge --> Spawn["Host Process Execution (Steam, CS2, VS Code)"]
```

### Key Engineering Capabilities
- **Tri-Modal Routing**: Dispatches web links, embedded modal iframes, or native Windows executables.
- **Client-Side Antitamper Shield**: Intercepts DevTools inspection, monitors DOM tampering, and protects sensitive endpoints.
- **Progressive Web App**: Offline capability via service worker caching.

[Read Dashboard Architecture Guide](../apps/protutechdash/index.md)

</div>

<div class="pt-slide" data-title="CS2 Tactical Stratbook" markdown="1">

## Slide 2: CS2 Tactical Stratbook & Trajectory Engine

A realtime competitive playbook, 2D vector whiteboard, and grenade utility calculator built with Vue 3, TypeScript, and Socket.IO.

```mermaid
graph LR
    World3D["Valve 3D Coordinates (X, Y, Z)"] --> Matrix["Map Overview Calibration"]
    Matrix --> Radar2D["1024x1024 Radar Matrix"]
    Radar2D --> Percent["Web Normalized Percentage"]
    Percent --> Bezier["Cubic Bézier Parabolic Flight Arc"]
```

### Highlights
- **Coordinate Transformation**: Bidirectional mapping between Source 2 in-game `setpos` vectors and normalized radar percentages.
- **Ballistic Physics Math**: Evaluates cubic Bézier curves with normal vector apex elevation to model projectile flight.
- **Collaborative Sync**: Multiuser room sessions synchronizing drawings, cards, and cursor positions at 30 Hz.

[Read CS2 Tactical Stratbook Guide](../apps/cs2nades/index.md)

</div>

<div class="pt-slide" data-title="ProtutechChat Platform" markdown="1">

## Slide 3: ProtutechChat & LiveKit WebRTC Voice

A sovereign communications platform combining federated Matrix messaging with studio-grade LiveKit WebRTC low-latency audio.

| Feature Layer | Text Messaging Subsystem | Voice & Media Subsystem |
| :--- | :--- | :--- |
| **Protocol** | Matrix Client-Server API v1.11 | LiveKit WebRTC SFU |
| **Transport** | HTTPS Long Polling & Sliding Sync | UDP Datagrams over DTLS-SRTP |
| **Latency** | $80\text{ ms} - 250\text{ ms}$ | $< 30\text{ ms}$ Real-time Media |
| **Native Integration** | Virtualized DOM Windowing | Windows WASAPI Loopback Capture |

- **Sliding Sync (MSC3575)**: Reduces initial sync payload from 5 MB to $< 25\text{ KB}$.
- **Studio Audio**: Captures full 48kHz stereo system sound and microphone audio.

[Read ProtutechChat Guide](../apps/protutechchat/index.md)

</div>

<div class="pt-slide" data-title="aiVault Sovereign AI" markdown="1">

## Slide 4: aiVault & Distributed GPU Compute

A sovereign AI platform routing containerized OpenWebUI interfaces on Proxmox to a high-performance bare metal GPU workstation.

```mermaid
graph LR
    UI["OpenWebUI (LXC 104)"] --> Mem0["Mem0 Memory Gateway"]
    Mem0 <--> Qdrant["Qdrant Vector Database"]
    UI -->|2.5 GbE Private LAN| GPU["Dedicated GPU Node (CUDA Tensor Cores)"]
    GPU --> Models["Llama 3.3 70B & DeepSeek-V2 MoE"]
```

- **Data Sovereignty**: Zero queries or chat messages leave the internal network.
- **Cognitive Memory**: Fact extraction and semantic retrieval via 768d vector embeddings.
- **High Throughput**: Exceeds 80 tokens per second on 7B models over a 2.5 GbE backplane.

[Read aiVault Guide](../apps/aivault/index.md)

</div>

<div class="pt-slide" data-title="Anime AI Agent Companion" markdown="1">

## Slide 5: Anime AI Agent & Live2D Companion

A real-time multi-modal companion orchestrating computer vision, local speech transcription, neural reasoning, and Live2D mesh deformation.

```mermaid
graph LR
    Cam["Webcam (OpenCV Motion Delta)"] --> Brain["Local LLM Brain (DeepSeek-V2 / Qwen2.5)"]
    Mic["Whisper STT (large-v3-turbo)"] --> Brain
    Brain --> TTS["Neural Voice (Kokoro / GPT-SoVITS)"]
    Brain --> VTS["VTube Studio API (Live2D Morph Mesh)"]
```

- **Motion-Triggered Vision**: Only processes room frames when pixel luminance delta exceeds 12% to preserve GPU thermals.
- **Emotion State Machine**: Structured tags (`[EMOTE: blush]`) dynamically actuate Live2D expressions via WebSockets.

[Read Anime AI Agent Guide](../apps/anime-ai-agent/index.md)

</div>

<div class="pt-slide" data-title="Tower of Habits RPG" markdown="1">

## Slide 6: Tower of Habits: Citadel of Ascension

A self-hosted retro pixel-art RPG productivity and wellness platform built on a 100% positive-reinforcement philosophy.

```mermaid
graph TD
    Actions["Real-Life Accomplishments (Walking, Cooking, Studying)"] --> Express["API Gateway (:3000)"]
    Express --> XP["Instant Gold & Ascension XP"]
    Express --> Grocy["Grocy ERP Sync (Pantry & Fridge Stock)"]
    Express --> Workout["Equipment-Aware Dungeon (Balance Board & Dumbbells)"]
    XP --> Tower["Deterministic Infinite Floor Climb (10,000+ Levels)"]
```

- **Zero HP Penalty**: Pausing activities causes zero character damage or setbacks.
- **Grocy ERP Integration**: Cooking meals decrements live pantry items via self-hosted Grocy API.

[Read Tower of Habits Guide](../apps/tower-of-habits/index.md)

</div>

<div class="pt-slide" data-title="Workstation Daemons & Power Engine" markdown="1">

## Slide 7: Windows Workstation Daemons & Real-Idle Hook

Coordinating background daemons, 4K game streaming, Discord RPC telemetry, and dual-GPU power conservation.

```mermaid
graph LR
    WinHook["Win32 Real-Idle Hook (>2px Filter)"] --> DPMS["DPMS Display Standby (No GPU Halting)"]
    Mining["Kryptex Mining Daemons (CUDA)"] --> DPMS
    proxDiscord["proxDiscord Engine (:8989)"] --> RPC["Discord Profile Rich Presence"]
    Sunshine["Sunshine NVENC (:47984)"] --> Stream["Moonlight 4K/120Hz Streaming"]
```

- **Huion/Gamepad Noise Filtering**: Filters out high-frequency digitizer polling to eliminate false wakeups.
- **Multi-Screen Telemetry**: Auto-rotates Proxmox metrics, game detection, mining stats, and ping to Discord profile.

[Read Workstation Overview](../apps/workstation/overview.md)

</div>

</div>
