# Apple-Style Engineering Portfolio & Resume Showcase

The **Portfolio & Resume Showcase** (`C:\Users\Andre\.gemini\antigravity\scratch\portfolio`) is a client-side web application designed to demonstrate Andrew's (`@IAndrexI`) complete engineering spectrum: self-hosted **Proxmox VE** hypervisor infrastructure, **Protutech** homelab microservices, background automation daemons, and open-source **GitHub** projects.

---

## 1. Design Language & UX Mechanics

Inspired by modern Apple Keynote and iOS design conventions, the portfolio showcases system architectures without exposing sensitive production IPs or tokens:

```mermaid
graph TD
    subgraph UIComponents["User Interface Architecture"]
        Island["Dynamic Island Glass Navigation Bar<br/>(backdrop-filter: blur(25px))"]
        BentoGrid["Keynote-Style Bento Cards<br/>(Scroll-driven scale & hover expansion)"]
        AppSheets["Interactive Sheet Modal System<br/>(Deep architecture notes & resume highlights)"]
        ThemeEngine["Protutech Multi-Palette Theme Switcher<br/>(Obsidian Neon, Adobe, Emerald, Ember)"]
    end

    subgraph MockupEngines["Realistic Mini Application Chrome"]
        M_Dash["ProtutechDash Periodic Table Preview"]
        M_PVE["Proxmox VE CPU/RAM Telemetry & LXC Tree"]
        M_CS2["CS2 Tactics Board Ballistics Trajectories"]
        M_RPC["Discord Rich Presence Active Server Card"]
        M_DNS["DNSfilters AdGuard Metrics & CI/CD Status"]
    end

    Island --> BentoGrid
    BentoGrid --> AppSheets
    BentoGrid --> MockupEngines
    ThemeEngine --> UIComponents
```

---

## 2. Core Features

### 1. Dynamic Island Glass Header
A floating glass pill fixed to the viewport top utilizing hardware-accelerated CSS blur filters, containing quick filters (All, Proxmox, GitHub, Full Stack, Automation, Game Tech) and dark/light mode toggles.

### 2. High-Fidelity Mini Application Window Previews
Rather than static screenshots that can leak private hostnames or credentials, each project card renders a dynamic DOM-based application mockup:
- Realistic macOS/Windows window chrome (traffic light buttons, breadcrumb paths).
- Live CSS-animated meters showing CPU, memory, and packet throughput.
- Visual previews for Pelican Game Panel, Seafile Cloud, Vaultwarden, Navidrome/Soulseek, and Voron 2.4.

### 3. Integrated Resume View
Includes a clean, modal-driven Resume presentation featuring:
- Core technical competencies matrix (Virtualization, Networking & Security, Full-Stack, Automation, Hardware & Embedded).
- Quantifiable engineering bullet points tailored for technical recruiter walkthroughs.
- Protected layout with print/save interceptors to preserve presentation fidelity.

---

## 3. Deployment & Self-Hosting

The portfolio runs as a purely static, client-side bundle with zero backend dependencies:

```bash
# Run locally with lightweight Python HTTP server
cd C:\Users\Andre\.gemini\antigravity\scratch\portfolio
python -m http.server 3000
```

### Proxmox LXC Deployment Script
```bash
# Deploys directly into an isolated Debian LXC container with Caddy
bash deploy-proxmox-lxc.sh
```
