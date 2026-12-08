# Minecraft Server Modpack Converter

**Minecraft Server Modpack Converter** (`mc-server-converter` / `minecraftserver`) is a self-hosted web application and automated pipeline that transforms client modpacks (CurseForge `.zip`, Modrinth `.mrpack`, or custom archives) into ready-to-run, high-performance dedicated server packages.

---

## 1. Core Conversion Engine

```mermaid
flowchart TD
    Upload["Upload Client Modpack (.zip / .mrpack)"] --> Extract["Extraction & Manifest Inspection"]
    
    subgraph InspectionEngine["AST & Metadata Analyzer (converter_engine.py)"]
        Extract --> Check150["Check against 150+ Blacklisted Client Mods"]
        Extract --> InspectJSON["Inspect fabric.mod.json / quilt.mod.json (Environment: client)"]
        Extract --> InspectTOML["Inspect META-INF/mods.toml (side: CLIENT)"]
    end

    subgraph StrippingPhase["Mod Purge & Cleanup"]
        Check150 & InspectJSON & InspectTOML --> Purge["Purge Client Only Mods<br/>(Sodium, Iris, JourneyMap, SoundPhysics, Minimaps, Shaders)"]
    end

    subgraph OptimizationInjection["Server Performance Injection (converter_catalog.py)"]
        Purge --> DetectLoader{"Loader Type?"}
        DetectLoader -->|Fabric / Quilt| InjectFabric["Inject: Lithium, FerriteCore, Krypton, C2ME, ModernFix, Chunky"]
        DetectLoader -->|Forge / NeoForge| InjectForge["Inject: FerriteCore, ModernFix, Canary, Chunky"]
    end

    subgraph PackagingPhase["Runtime Bundle Generation"]
        InjectFabric & InjectForge --> GenConfig["Generate server.properties & eula.txt=true"]
        GenConfig --> GenFlags["Generate Aikar's G1GC Optimized Startup Scripts (run.sh / run.bat)"]
        GenFlags --> ZipOutput["Package Ready-to-Run Server Bundle (.zip) / Docker Spec"]
    end
```

---

## 2. Key Capabilities

### 1. Automated Client-Mod Stripping (Zero Crashes)
When client modpacks are dropped into a server, client-only classes trigger `ClassNotFoundException` and `PhysicalSide` crashes. The converter identifies and strips:
- Rendering engines & shaders (Iris, Oculus, Canvas).
- Client UI and minimaps (JourneyMap, Xaero's Minimap, AppleSkin, Jade, REI/JEI client plugins).
- Sound physics and cosmetic engines.

### 2. Performance & Garbage Collection Tuning
The engine bundles optimized launch scripts utilizing **Aikar's G1GC Java Flags**:

```bash
java -Xms10G -Xmx10G -XX:+UseG1GC -XX:+ParallelRefProcEnabled \
     -XX:MaxGCPauseMillis=200 -XX:+UnlockExperimentalVMOptions \
     -XX:+DisableExplicitGC -XX:+AlwaysPreTouch \
     -XX:G1NewSizePercent=30 -XX:G1MaxNewSizePercent=40 \
     -XX:G1ReservePercent=20 -XX:G1HeapWastePercent=5 \
     -XX:G1MixedGCCountTarget=4 -XX:InitiatingHeapOccupancyPercent=15 \
     -XX:G1MixedGCLiveThresholdPercent=90 -XX:G1RSetUpdatingPauseTimePercent=5 \
     -XX:SurvivorRatio=32 -XX:+PerfDisableSharedMem -XX:MaxTenuringThreshold=1 \
     -jar server.jar nogui
```

---

## 3. Deployment Options

### Proxmox VE 1-Liner LXC Installer
Inside the Proxmox Host Shell:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/IAndrexI/minecraftserver/main/install-proxmox-lxc.sh)"
```

- Prompts for container ID and RAM/CPU limits.
- Provisions a clean Debian 12 LXC container.
- Installs Python 3, FastAPI, and launches the web interface at `http://<CONTAINER-IP>:8080`.

### Docker Compose
```yaml
version: '3.8'
services:
  mc-converter:
    image: python:3.11-slim
    container_name: mc-converter
    ports:
      - "8080:8080"
    volumes:
      - .:/app
    working_dir: /app
    command: python app.py
    restart: unless-stopped
```
