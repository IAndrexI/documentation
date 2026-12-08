# Voron 2.4 CoreXY 3D Printer Infrastructure

The **Voron 2.4 CoreXY** (`github.com/IAndrexI/Voron2.4`) is a high-speed, custom-built 3D printing platform integrated into the Protutech homelab network. Running **Klipper** firmware with Moonraker API and Mainsail web interface, it provides rapid physical prototyping for custom server brackets, sensor mounts, and workstation cable management.

---

## 1. System Topology & Network Stack

```mermaid
graph TD
    subgraph VoronChamber["Voron 2.4 CoreXY Hardware"]
        MCU_Toolhead["Toolhead MCU (CanBus / USB)"]
        MCU_Main["Main Controller Board (Octopus / BTT)"]
        QuadGantry["Flying Gantry (Quad Z-Motors & Stealthburner)"]
        Sensors["Chamber Temp / Hall-Effect Endstops / Eddy Probe"]
    end

    subgraph HostCompute["Raspberry Pi / Host SBC (Klipper Node)"]
        Klipper["Klipper Motion Control Daemon"]
        Moonraker["Moonraker REST & WebSocket API (:7125)"]
        Mainsail["Mainsail Responsive Web UI (:80)"]
        Camera["Crowsnest MJPEG / WebRTC Camera Daemon"]
    end

    subgraph HomelabNetwork["Protutech LAN & Security"]
        Workstation["Windows Workstation (CAD & Slicing)"]
        ReverseProxy["Nginx SSL Reverse Proxy (3dprint.protutech.vip)"]
    end

    Sensors & QuadGantry --> MCU_Main & MCU_Toolhead
    MCU_Main & MCU_Toolhead <-->|Serial / CanBus Protocol| Klipper
    Klipper <--> Moonraker
    Moonraker <--> Mainsail
    Moonraker <--> Camera
    Mainsail & Moonraker <--> ReverseProxy
    Workstation -->|Direct G-Code Upload via API| Moonraker
```

---

## 2. Firmware Tuning & Hardware Specs

| Subsystem | Component / Specification | Tuning & Architectural Details |
| :--- | :--- | :--- |
| **Motion Kinematics** | CoreXY with Quad Independent Z (QGL) | Automated Quad Gantry Leveling within $0.005\text{ mm}$ tolerance |
| **Firmware Engine** | Klipper v0.12+ with Input Shaping | Active accelerometer vibration resonance testing (MZV/EI shapers) |
| **Extrusion System** | Stealthburner with Clockwork 2 Extruder | High-flow hotend with hardened steel nozzle for composite carbon-fiber filaments |
| **Telemetry & API** | Moonraker API (Port 7125) | Exposes printer temps, progress, camera streams, and emergency power cutoffs |
| **Slicing Integration** | OrcaSlicer / PrusaSlicer on Workstation | 1-click network upload, automatic chamber pre-heat, and filament flow compensation |
