# Kryptex Sleep Companion & Attached Win32 Overlay

The **Kryptex Sleep Companion** (`E:\AI\KryptexAutoSleep`) is a high-performance, low-level Windows background utility and WPF companion overlay engineered to solve power consumption and monitor lifespan issues on dual-GPU mining and AI compute rigs.

Unlike standard Windows sleep (which halts CPU execution and terminates GPU mining threads), the Companion triggers **Display Power Management Signaling (DPMS)** monitor standby while keeping all background CUDA, mining, and AI inference daemons running at 100% capacity.

---

## 1. Architectural Highlights

```mermaid
flowchart TD
    subgraph Host["Windows 11 Workstation"]
        subgraph InputHook["Real-Idle Input Detection Subsystem"]
            Cursor[GetCursorPos: Cursor Delta > 2px]
            Keys[GetAsyncKeyState: Physical Keystrokes VK 8-222]
            NoiseFilter[Drawing Tablet & Gamepad Polling Filter]
            Reset[ResetActivity / Idle Timer Reset]
            
            Cursor --> Reset
            Keys --> Reset
            NoiseFilter -.->|Noise Dropped| Cursor
        end

        subgraph Overlay["WPF Attached Companion Toolbar"]
            KryptexHook[EnumWindows / GetWindowRect Hook]
            Dock[Dynamic Screen Snapping to Kryptex Window Header]
            TimeoutInput[Interactive Time String Parser: '20 min' / '20 sec']
            Buttons[Auto Sleep Toggle / Instant Sleep Now]
        end

        subgraph PowerManager["Win32 DPMS Power Manager"]
            TimerCheck{Idle Time >= Threshold?}
            GraceCheck{Wake Grace Active?}
            DPMSBroadcast[SendMessage: SC_MONITORPOWER = 2]
            MonitorState[Monitors Enter Standby / GPU Keeps Mining]
        end
    end

    KryptexHook --> Dock
    TimeoutInput --> TimerCheck
    Buttons --> DPMSBroadcast
    Reset --> TimerCheck
    TimerCheck -->|Yes| GraceCheck
    GraceCheck -->|No| DPMSBroadcast
    DPMSBroadcast --> MonitorState
```

---

## 2. Real-Idle Detection & Noise Filtering

Standard Windows idle tracking via `GetLastInputInfo()` suffers from severe false wakeups caused by:
1. **Huion / Wacom Drawing Tablets**: High-frequency USB digitizer polling signals that Windows classifies as input events even when the pen is resting.
2. **Game Controllers**: Micro-jitter from analog stick potentiometers reporting fractional axis state changes.

To eliminate ghost wakeups, the companion implements custom Win32 user input polling using P/Invoke:

```csharp
public static bool CheckForUserInput() {
    bool inputDetected = false;

    // 1. Mouse movement: Require genuine physical displacement (> 2 pixels)
    POINT pt;
    if (GetCursorPos(out pt)) {
        if (lastX != -1) {
            int dx = Math.Abs(pt.x - lastX);
            int dy = Math.Abs(pt.y - lastY);
            if (dx > 2 || dy > 2) {
                inputDetected = true;
            }
        }
        lastX = pt.x;
        lastY = pt.y;
    }

    // 2. Mouse click states (VK_LBUTTON, VK_RBUTTON, VK_MBUTTON)
    if ((GetAsyncKeyState(1) & 0x8000) != 0 || 
        (GetAsyncKeyState(2) & 0x8000) != 0 || 
        (GetAsyncKeyState(4) & 0x8000) != 0) {
        inputDetected = true;
    }

    // 3. Physical keyboard keys (VK 8 to 222)
    if (!inputDetected) {
        for (int k = 8; k <= 222; k++) {
            if ((GetAsyncKeyState(k) & 0x8000) != 0) {
                inputDetected = true;
                break;
            }
        }
    }

    return inputDetected;
}
```

---

## 3. Dynamic Window Hooking & Bound Application Option

The companion window automatically detects and binds to the **Kryptex** desktop application. Instead of acting as an external floating overlay that gets lost or disappears when closed, it binds directly to the Kryptex window lifecycle:

- **Window Lifecycle Binding**:
  - **Open**: When Kryptex is launched or shown from the system tray, the companion automatically appears and docks into the window header.
  - **Minimize**: When Kryptex is minimized (`IsIconic(hWnd)`), the companion automatically minimizes/hides with it.
  - **Close / Tray**: When Kryptex is closed to the system tray (`!IsWindowVisible(hWnd)`), the companion option hides cleanly.
  - **Permanent Option**: The standalone close ("X") button was removed from the widget; it functions as a permanent built-in option directly inside Kryptex that toggles ON/OFF without disappearing.
- **Coordinate Tracking & Multi-Monitor Support**: Continuously monitors the target window's `RECT` using `GetWindowRect` and `SetWindowPos`, supporting negative monitor boundaries (e.g. secondary displays at `X = -2560` or `Y = -1440`) and High-DPI scaling.
- **Z-Order Ownership**: Uses Win32 `SetOwner` (`GWL_HWNDPARENT`) to keep the option bar permanently paired with Kryptex in Windows Z-order.

---

## 4. DPMS Monitor Standby vs PC Sleep

Standard PC sleep halts GPU PCIe bus operations and shuts down mining workers. The companion utilizes the Win32 `WM_SYSCOMMAND` interface:

```powershell
$HWND_BROADCAST = [IntPtr]0xffff
$WM_SYSCOMMAND = 0x0112
$SC_MONITORPOWER = 0xf170
$MONITOR_OFF = 2

# Broadcast display power down
[Win32OverlayClean]::PostMessage($HWND_BROADCAST, $WM_SYSCOMMAND, [IntPtr]$SC_MONITORPOWER, [IntPtr]$MONITOR_OFF)
```

### Wakeup Grace Period (Anti-Flicker)
To prevent immediate re-triggering upon monitor wake-up, the script enforces a **10-second post-wake grace period**:
- Once input is detected while monitors are off, display power is restored.
- The idle timer is locked for 10 seconds, ensuring that initial cursor movement does not register as a sleep trigger.

---

## 5. Global Hotkeys & Configuration

The companion registers system-wide hotkeys via `RegisterHotKey`:
- **`Win + Shift + L`** or **`Ctrl + Alt + L`**: Instantly forces display standby.

### Configuration Schema (`config.json`)

```json
{
  "timeText": "20 min",
  "seconds": 1200,
  "autoSleepEnabled": true
}
```

The time parser supports arbitrary user inputs: `20 min`, `20m`, `45 sec`, `30s`, automatically normalizing to seconds and persisting to disk.
