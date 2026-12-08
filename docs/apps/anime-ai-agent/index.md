# Anime AI Agent: Multi-Modal Autonomous Companion

The **Anime AI Agent** (`C:\Users\Andre\.gemini\antigravity\scratch\anime-ai-agent`) is an interactive, multi-modal autonomous companion pipeline that integrates real-time computer vision, local neural speech-to-text (STT), high-speed large language model (LLM) inference, neural voice synthesis (TTS), and real-time Live2D avatar orchestration via VTube Studio.

---

## 1. System Topology & Pipeline

```mermaid
sequenceDiagram
    autonumber
    participant Cam as Webcam Vision Subsystem (OpenCV)
    participant Mic as Faster-Whisper STT (large-v3-turbo)
    participant Brain as Local LLM Brain (DeepSeek-V2 / Qwen2.5)
    participant TTS as Neural Audio Synthesizer (Kokoro / GPT-SoVITS)
    participant VTS as VTube Studio (Live2D WebSocket API :8001)

    par Vision Sensing
        Cam->>Cam: Capture Frame (640x480)
        Cam->>Cam: Motion Detection (Threshold > 0.12)
        Cam-->>Brain: Downscaled Frame (512x512 VLM buffer)
    and Audio Sensing
        Mic->>Mic: Record Buffer (16kHz, Energy > 1000)
        Mic-->>Brain: Transcribed Text Query
    end

    Note over Brain: Inject Persona ("Lumiko") + Room Vision Context
    Brain->>Brain: Stream Tokens & Parse Emotion Tag ([EMOTE: happy])

    par Avatar Animation
        Brain->>VTS: WebSocket Message: Trigger Expression ("Expression_Smile")
        VTS->>VTS: Morph Live2D Avatar Facial Mesh
    and Speech Synthesis
        Brain->>TTS: Synthesis Payload (af_heart / 24kHz)
        TTS->>VTS: Audio Lip-Sync Phonemes
        TTS-->>Mic: Spoken Audio Output
    end
```

---

## 2. Hardware Architecture & Dual-GPU Allocation

The agent is designed to leverage high-end NVIDIA GPU compute (optimized for dual GPU setups):

| Workload Pipeline | Hardware Allocation (Dual GPU) | Hardware Allocation (Single GPU) |
| :--- | :--- | :--- |
| **LLM Dialogue Brain** | **GPU 0**: `DeepSeek-V2-Lite-Chat` (MoE) or `Qwen2.5-14B-Instruct` | `Qwen2.5-VL-7B-Instruct` (Unified VLM) |
| **Vision Preprocessing** | CPU OpenCV background thread with delta calculation | CPU OpenCV background thread |
| **Speech-to-Text (STT)** | **GPU 1**: `faster_whisper` (`large-v3-turbo`, float16) | CPU with INT8 quantization |
| **Neural Voice (TTS)** | **GPU 1**: `GPT-SoVITS v2` / `CosyVoice 2` | `Kokoro-82M` (~300MB VRAM or fast CPU) |
| **Live2D Renderer** | Windows Host DWM / VTube Studio GPU rendering | Windows Host DWM / VTube Studio GPU rendering |

---

## 3. Computer Vision Subsystem (`webcam_vision.py`)

Rather than bombarding the VLM with every video frame (which saturates VRAM and spikes GPU thermals), the vision subsystem uses an intelligent **difference-triggered acquisition loop**:

1. **Resolution Downscaling**: Frames are grabbed at $640 \times 480$ and downscaled to $512 \times 512$ for the VLM.
2. **Motion Delta Threshold**: Computes frame-to-frame pixel luminance deltas. Only if motion exceeds `motion_threshold: 0.12` does the frame become a candidate.
3. **Rate Limiting**: Enforces `min_interval_seconds: 4.0` between VLM visual inspections to prevent API thrashing.

---

## 4. Live2D Synchronization via VTube Studio

The agent communicates with VTube Studio over local WebSockets (`ws://127.0.0.1:8001/api`):

### Emotion Mapping Matrix

The orchestrator inspects the generated text for structured emotion tags and fires the corresponding Live2D expression hotkey:

| LLM Output Tag | VTube Studio Target Expression | Visual Facial Reaction |
| :--- | :--- | :--- |
| `[EMOTE: blush]` | `Expression_Blush` | Cheeks redden, soft shy gaze |
| `[EMOTE: happy]` | `Expression_Smile` | Warm smile, eyes curved, subtle head bob |
| `[EMOTE: pout]` | `Expression_Pout` | Puffed cheeks, slight head turn |
| `[EMOTE: angry]` | `Expression_Angry` | Furrowed brow, sharp gaze |
| `[EMOTE: shocked]` | `Expression_Surprised` | Wide eyes, parted mouth |
| `[EMOTE: smug]` | `Expression_Smug` | Raised single brow, sly half-grin |
| `[EMOTE: wink]` | `Expression_Wink` | Single eye closure |

---

## 5. Execution & Configuration

The master configuration lives in `config.yaml`. Launching the agent:

```bash
# Activate environment
cd C:\Users\Andre\.gemini\antigravity\scratch\anime-ai-agent
python agent_orchestrator.py
```
