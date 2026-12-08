# Windows Virtual Desktop Shortcut Blocker

**Windows Disable New Desktop** (`windowsDesktopDisableBind`) is a low-overhead, user-mode keyboard hook utility built for Windows 11. It suppresses the intrusive **`Win + Ctrl + D`** hotkey that accidentally creates new virtual desktops during high-speed gaming or multi-key developer shortcuts.

---

## 1. Problem Statement & System Level Behavior

In Windows 10 and 11, the key combination:
$$\text{Win} + \text{Ctrl} + \text{D}$$
forces the Windows Desktop Window Manager (DWM) and Explorer shell to instantiate a brand-new virtual desktop, instantly switching active focus away from running full-screen games (like Counter-Strike 2) or IDE windows.

In competitive esports and fast keyboard workflows, pressing `Ctrl` (crouch/modifier), `D` (strafe right), and brushing the `Win` key causes catastrophic context loss.

---

## 2. Low-Level Hook Implementation

The utility runs via AutoHotkey v2 as a native Windows keyboard hook (`SetWindowsHookEx` with `WH_KEYBOARD_LL`):

```autohotkey
#Requires AutoHotkey v2.0
#SingleInstance Force

; Tray Icon and Tooltip Configuration
TraySetIcon("shell32.dll", 110)
A_IconTip := "Disable Win+Ctrl+D (Virtual Desktop)"

; Suppress Win + Ctrl + D
*#^d:: {
    ; Hotkey intercepted: return without passing to DWM/Explorer
    return
}
```

### Key Behavioral Guarantees:
- **Zero Impact on `Win + D`**: Minimizing/restoring all windows via standard `Win + D` remains 100% operational.
- **Zero Impact on `Ctrl + D`**: Browser bookmarking, terminal EOF, and IDE duplicate-line shortcuts remain unaffected.
- **Selective Wildcard Masking**: The `*` prefix ensures the hotkey is caught regardless of `Shift` or `Alt` states.

---

## 3. Deployment & Lifecycle

The utility is deployed to `%LOCALAPPDATA%\DisableNewDesktop` and integrated into the Windows User Startup folder:

```powershell
# PowerShell One-Click Setup
powershell -ExecutionPolicy Bypass -File .\install.ps1
```

1. Checks for AutoHotkey v2 runtime via `winget` or direct binary detection.
2. Copies `disable_new_desktop.ahk` into the persistent local app directory.
3. Places a shortcut in `shell:startup` (`AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup`).
4. Launches silently with a green system tray icon for status verification.
