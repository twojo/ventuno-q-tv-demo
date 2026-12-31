# AI-Driven Google TV & Flipper Zero Live Demo Kit

A complete hardware, software, and networking reference for running live, side-by-side AI hardware-hacking demos at tradeshows, workshops, and training sessions. 

Using an **Arduino VENTUNO Q** (Ubuntu/Debian ARM64) as the presenter workstation, this kit lets **Claude Code** autonomously inspect, debloat, and build custom ad-free launchers for a **Google TV** device over ADB—while mirroring the TV live via `scrcpy` and controlling physical booth hardware via a USB-connected **Flipper Zero**.

---

## Table of Contents
1. [Reference Architecture & Software Communication](#1-reference-architecture--software-communication)
2. [Operating Systems & Software Stack](#2-operating-systems--software-stack)
3. [Physical Wiring & Projector Topology](#3-physical-wiring--projector-topology)
4. [Bill of Materials (BOM) & Included Hardware](#4-bill-of-materials-bom--included-hardware)
5. [Visuals & Screenshot Layout](#5-visuals--screenshot-layout)
6. [Step-by-Step Setup Commands](#6-step-by-step-setup-commands)
7. [Pairing & Controlling Flipper Zero over USB-C](#7-pairing--controlling-flipper-zero-over-usb-c)
8. [Flipper Zero + GPIO Shields/Hats: Live Audience Demos](#8-flipper-zero--gpio-shieldshats-live-audience-demos)
9. [Test Setup & Pre-Flight Checklist](#9-test-setup--pre-flight-checklist)
10. [Resetting Between Sessions](#10-resetting-between-sessions)

---

## 1. Reference Architecture & Software Communication

The entire demo is designed so the audience sees **both** the AI's terminal reasoning and the live Google TV screen on a single conference room projector or tradeshow display.

```mermaid
flowchart LR
    subgraph Cloud ["Cloud API"]
        Anthropic["Anthropic API<br/>(Claude)"]
    end

    subgraph Network ["Private Demo Subnet (192.168.8.0/24)"]
        Router["Travel Router<br/>(GL.iNet Slate 7)<br/>AP Isolation: OFF"]
    end

    subgraph Brain ["Arduino VENTUNO Q (Ubuntu ARM64)"]
        Claude["Claude Code CLI<br/>(Left Window)"]
        ADB["ADB Client<br/>(TCP :5555)"]
        Scrcpy["scrcpy Mirror<br/>(Right Window)"]
        Serial["Serial Bridge<br/>(/dev/ttyACM0)"]
    end

    subgraph Target ["Target Media Device"]
        GTV["Google TV Streamer /<br/>Chromecast with Google TV<br/>(Android TV OS)"]
        Dummy["HDMI Dummy Plug<br/>(1080p/4K EDID)"]
    end

    subgraph Hardware ["Physical Control"]
        Flipper["Flipper Zero<br/>+ GPIO Shields"]
    end

    subgraph Display ["Venue Display"]
        Projector["Conference Projector /<br/>Tradeshow Commercial TV"]
    end

    Claude <-->|"HTTPS (TLS)"| Router
    Router <-->|"Venue Wi-Fi / Phone Tether"| Anthropic
    Claude -->|"Shell Commands"| ADB
    Claude -->|"CLI / Python pyserial"| Serial
    ADB <-->|"ADB over Wi-Fi / Ethernet"| Router
    Router <-->|"Local LAN"| GTV
    GTV -.->|"Video Stream via ADB"| Scrcpy
    GTV --- Dummy
    Serial <-->|"USB-C CDC-ACM"| Flipper
    Flipper -.->|"IR / Sub-GHz / BLE"| Projector
    Brain ===|"HDMI Out (1080p/4K)"| Projector
```

### How the Software & UI Talk to One Another
* **Presenter Desktop (X11/Wayland on VENTUNO Q):** Split into two side-by-side windows—**Claude Code** in a terminal on the left, and **`scrcpy`** mirroring the Google TV on the right.
* **Claude Code $\rightarrow$ Google TV:** Claude executes local `adb shell` commands (`pm disable-user`, `pm list packages`, `adb install`) over the private LAN to inspect, debloat, and push custom APKs to the Google TV.
* **Google TV $\rightarrow$ `scrcpy`:** `scrcpy` pushes a lightweight server binary over the same ADB connection, captures the Android TV framebuffer (enabled by the HDMI dummy plug), and streams H.264 video back to the VENTUNO Q desktop at ~60fps.
* **Claude Code $\rightarrow$ Flipper Zero:** Claude invokes a local Python/CLI script writing to `/dev/ttyACM0` (USB CDC-ACM serial). The Flipper Zero's built-in CLI executes hardware commands (IR transmit, GPIO/UART bridge, Sub-GHz) in real time.

---

## 2. Operating Systems & Software Stack

| Device | Operating System | Role & Key Software |
| :--- | :--- | :--- |
| **Arduino VENTUNO Q** | **Ubuntu / Debian (ARM64)** | Presenter workstation. Runs `claude` (Claude Code CLI), `adb`, `scrcpy`, `python3-serial`, and desktop environment. |
| **Google TV Streamer / Chromecast** | **Android TV OS (Android 12–14)** | Target device. Developer Mode & ADB Debugging enabled. Runs stock Google TV launcher (replaced live during demo). |
| **Travel Router (GL.iNet)** | **OpenWrt (Linux)** | Provides an isolated local subnet (`192.168.8.0/24`) with Client Isolation disabled so ADB works reliably in any venue. |
| **Flipper Zero** | **Flipper Firmware (FreeRTOS)** | USB-C serial peripheral. Exposes interactive CLI on `/dev/ttyACM0` for IR, Sub-GHz, NFC, BadBT, and GPIO hat control. |
| **Venue TV / Projector** | **Tizen / webOS / Dumb Display** | Passive HDMI monitor. Receives video *only* from the VENTUNO Q (never relies on the venue TV's smart OS). |

---

## 3. Physical Wiring & Projector Topology

### What Plugs Into Where?
> **Critical Rule:** Both the VENTUNO Q and the Google TV device are HDMI **outputs**. Never plug them into each other.

```text
[ Power Strip / Multi-Port GaN Brick ]
   ├──> USB-C PD (20V/3A, 60W+) ──> [ Arduino VENTUNO Q ]
   ├──> USB-C (5V/1.5A)         ──> [ Google TV Device ]
   └──> USB-C (5V/3A)           ──> [ Travel Router ]

[ Arduino VENTUNO Q ]
   ├── HDMI Out (Full-size) ──────> [ Conference Room Projector / Booth TV ]
   ├── USB-A Port 1         ──────> [ USB-A to USB-C Cable ] ──> [ Flipper Zero ]
   ├── USB-A Port 2         ──────> [ Wireless Keyboard/Mouse Dongle ] (or use BT 5.3)
   └── Wi-Fi 6 / Ethernet   ──────> [ Travel Router (192.168.8.x) ]

[ Google TV Device ]
   ├── HDMI Out             ──────> [ 4K/1080p HDMI Dummy Plug ] (forces video render)
   └── Wi-Fi / Ethernet     ──────> [ Travel Router (192.168.8.x) ]
```

---

## 4. Bill of Materials (BOM) & Included Hardware

| Qty | Item | Purpose | Notes / Purchase Links |
| :-: | :--- | :--- | :--- |
| 1 | **Arduino VENTUNO Q** | Main Linux demo host | ARM64, 40 TOPS NPU, 1× HDMI, 2× USB-A 3.0, Wi-Fi 6, BT 5.3. |
| 1 | **65W+ USB-C PD Power Supply** | Powers VENTUNO Q | Must support **20V/3A** (or use 12V/5A 5.5×2.1mm barrel jack). |
| 1 | **Google TV Device + Remote** | Target Android TV box | [Google TV Streamer (4K)](https://store.google.com/us/product/google_tv_streamer?hl=en-US), [Chromecast with Google TV](https://www.ebay.com/b/Google-Chromecast-with-Google-TV-Media-Streamers/168058/bn_7117783163), or onn. 4K Box. |
| 1 | **HDMI Dummy Plug (EDID)** | Tricks Google TV into rendering | 1080p or 4K headless display emulator (~$6). Prevents `scrcpy` black screen. |
| 1 | **Travel Router** | Private LAN for ADB | e.g., GL.iNet Slate 7 / Beryl AX. Bypasses venue Wi-Fi client isolation. |
| 1 | **Flipper Zero** | Physical IR / RF / GPIO bridge | Includes USB-A to USB-C data cable (verify it's a data cable, not charge-only). |
| 1 | **Full-Size HDMI Cable** | Connects VENTUNO Q to projector | 6ft–10ft spare cable in case venue podium cable is damaged. |
| 1 | **Keyboard & Mouse** | Controls VENTUNO Q desktop | Compact wireless combo (Bluetooth or 2.4GHz USB dongle). |
| 1 | **Compact Power Strip** | Podium power distribution | Needs at least 3 outlets/ports for VENTUNO Q, Google TV, and Router. |
| *Opt.* | **Powered USB-C Hub** | Wired ADB fallback | Use if venue 2.4/5GHz RF spectrum is too congested for wireless ADB. |

---

## 5. Visuals & Screenshot Layout

Save your own captures into `docs/images/` using the relative paths below so they render automatically on GitHub:

* **Side-by-Side Presenter View:** ![Side-by-Side Demo View](docs/images/side-by-side-demo.png)
* **Physical Podium Wiring:** ![Hardware Kit Wiring](docs/images/hardware-wiring.jpg)
* **Google TV Before vs. After (Ad-Free Custom Launcher):** ![Launcher Comparison](docs/images/launcher-before-after.png)
* **Flipper Zero USB-C Serial Terminal:** ![Flipper CLI Bridge](docs/images/flipper-cli-demo.png)

*(See also: [Backup & Restore Scripts](scripts/reset_tv.sh) | [Flipper IR Bridge Script](scripts/flipper_ir.py))*

---

## 6. Step-by-Step Setup Commands

### Step 1: Install ADB, scrcpy, and Serial Tools on VENTUNO Q
```bash
sudo apt update && sudo apt install -y adb scrcpy python3-serial screen
adb --version && scrcpy --version
```

### Step 2: Install and Authenticate Claude Code
```bash
curl -fsSL https://claude.ai/install.sh | bash
exec "$SHELL"
claude auth login
claude --version
```

### Step 3: Enable Developer Mode on the Google TV Device
Using the Google TV remote (connected temporarily to a monitor, or before the event):
1. Navigate to **Settings > System > About**.
2. Click **Android TV OS build** **7 times** until *"You are now a developer"* appears.
3. Go to **Settings > System > Developer options** and enable **USB debugging** (and **Wireless debugging** on Android 13+).
4. Note the IP address under **Settings > System > About > Status** (e.g., `192.168.8.150`).

### Step 4: Pair & Connect ADB
**Option A — Standard ADB over Wi-Fi (Android 12 or older):**
```bash
adb connect 192.168.8.150:5555
# Check "Always allow from this computer" on the TV screen and click Allow
adb devices
```

**Option B — Wireless Debugging (Android 13/14+):**
```bash
# Get pairing port & 6-digit code from Developer Options > Wireless Debugging
adb pair 192.168.8.150:<PAIRING_PORT>
adb connect 192.168.8.150:<CONNECT_PORT>
adb devices
```

### Step 5: Launch the Side-by-Side Live Demo
Open two terminals on the VENTUNO Q desktop (projected to the audience):

**Terminal 1 (Right Half — Live Google TV Mirror):**
```bash
scrcpy --max-size 1280 --no-audio --window-title "Google TV Live"
```

**Terminal 2 (Left Half — Claude Code Agent):**
```bash
mkdir -p ~/tv-demo && cd ~/tv-demo
claude
```
> **Starter Prompt for Claude:** *"You have an active `adb` connection to a Google TV device. First, list all installed third-party and OEM bloatware packages and save a restore script locally. Then, wait for my approval before disabling telemetry or installing a custom ad-free launcher."*

---

## 7. Pairing & Controlling Flipper Zero over USB-C

You do **not** need Bluetooth pairing to control the Flipper Zero from the VENTUNO Q. Plugging it in via a **USB-A to USB-C data cable** exposes a virtual serial port (USB CDC-ACM) with immediate access to the Flipper CLI.

### 1. Grant Serial Port Permissions (One-Time Setup)
Add your Linux user to the `dialout` group so `claude` and Python can talk to the Flipper without `sudo`:
```bash
sudo usermod -aG dialout $USER
# Log out and back in (or reboot) for group changes to apply
```

### 2. Verify the USB-C Connection
Plug the Flipper Zero into the VENTUNO Q's USB-A port and run:
```bash
ls -l /dev/ttyACM*
# Expected output: crw-rw---- 1 root dialout ... /dev/ttyACM0
```
*(Ensure qFlipper is closed, as only one process can hold `/dev/ttyACM0` at a time.)*

### 3. Test Interactive CLI Access
```bash
screen /dev/ttyACM0 230400
```
Press **Enter** to see the `>: ` Flipper prompt. Type `device_info` or `led r 255` to verify control. Press `Ctrl+A` then `K`, then `Y` to exit `screen`.

### 4. Scriptable Claude-to-Flipper Bridge (`scripts/flipper_cmd.py`)
Save this helper script so Claude Code can fire Flipper commands directly from its bash tool:
```python
#!/usr/bin/env python3
import sys, time, serial

PORT = "/dev/ttyACM0"
BAUD = 230400

if len(sys.argv) < 2:
    print("Usage: python3 flipper_cmd.py '<flipper cli command>'")
    sys.exit(1)

cmd = sys.argv[1]
with serial.Serial(PORT, BAUD, timeout=1) as ser:
    ser.write(b"\r\n")
    time.sleep(0.1)
    ser.reset_input_buffer()
    ser.write((cmd + "\r\n").encode())
    time.sleep(0.3)
    print(ser.read_all().decode(errors="ignore"))
```
Make it executable and test sending an IR signal or vibrating the Flipper:
```bash
chmod +x scripts/flipper_cmd.py
./scripts/flipper_cmd.py "vibro 1"
./scripts/flipper_cmd.py "vibro 0"
# Example: Send a saved IR power command to a booth TV
./scripts/flipper_cmd.py "ir tx NEC 04 08"
```

---

## 8. Flipper Zero + GPIO Shields/Hats: Live Audience Demos

When the Flipper Zero is tethered to the Debian/Ubuntu VENTUNO Q on a shared projector screen, it becomes a **physical-world peripheral for your AI agent**. Here is what you can safely demonstrate live using common GPIO hats/shields (always restrict RF/Wi-Fi demos to your own test hardware):

| Shield / Hat | Connection Path | Live Audience Demo Ideas |
| :--- | :--- | :--- |
| **Built-in IR + Sub-GHz** *(No hat needed)* | VENTUNO Q $\rightarrow$ USB-C CLI | **AI Room Control:** Tell Claude *"turn on the booth TV, switch to HDMI 2, and toggle the smart-plug demo lamp"* using saved IR/Sub-GHz files on the Flipper's SD card. |
| **Wi-Fi Devboard (ESP32-S2 / S3 Marauder)** | VENTUNO Q $\rightarrow$ Flipper USB-UART Bridge $\rightarrow$ ESP32 | **Live RF/Wi-Fi Telemetry:** Claude queries the ESP32 over UART to scan your private demo SSIDs, visualize nearby 2.4GHz channel congestion, or log probe requests from your own test phone on screen. |
| **External CC1101 Sub-GHz Module** | Flipper GPIO (SPI) | **IoT Sensor Decoding:** Capture and decode weather station, tire pressure (TPMS), or 433MHz remote sensor packets in real time, then have Claude parse the raw hex into a live dashboard on the VENTUNO Q. |
| **NRF24 / 2.4GHz Shield** | Flipper GPIO (SPI) | **Wireless Peripheral Hygiene:** Demonstrate MouseJacking risks on an *unpatched test dongle you own*, letting Claude explain the vulnerability and mitigation live. |
| **GPS / Environmental Sensor Hat (BME280)** | Flipper GPIO (UART / I2C) | **AI Physical Sensing:** Stream live room temperature, humidity, or GPS telemetry into Claude Code so the AI can react to physical environmental changes on stage. |
| **Video Game Module (RP2040)** | Flipper GPIO | **Motion / IMU Triggering:** Use the RP2040's built-in gyroscope/accelerometer as a gesture controller to trigger Claude prompts or switch slides when you tilt the Flipper. |
| **Built-in BadBT (Bluetooth HID)** | Flipper BLE $\rightarrow$ Google TV | **Zero-Touch Provisioning:** Trigger a DuckyScript over Bluetooth to automatically navigate Google TV settings and enable Developer Mode without touching the physical remote. |

---

## 9. Test Setup & Pre-Flight Checklist

Run through this 5-minute checklist **before** stepping on stage or opening the tradeshow booth:

- [ ] **Power:** VENTUNO Q is on 65W+ USB-C PD (not a 5V phone charger).
- [ ] **Private Subnet:** Travel router is powered on; both VENTUNO Q and Google TV are connected to the router's SSID (not venue Wi-Fi directly).
- [ ] **Internet Uplink:** Travel router is tethered to your phone or bridged to venue Wi-Fi; `curl -I https://api.anthropic.com` returns `200`/`404` (reachable).
- [ ] **HDMI Dummy Plug:** Inserted into the Google TV device so Android renders frames for `scrcpy`.
- [ ] **ADB Verified:** `adb devices` lists `<IP>:<PORT> device` (not `unauthorized` or `offline`).
- [ ] **Mirroring Verified:** `scrcpy --max-size 1280 --no-audio` opens cleanly on the right half of the projected screen.
- [ ] **Flipper Verified:** `ls /dev/ttyACM0` exists and `./scripts/flipper_cmd.py "device_info"` returns hardware info.
- [ ] **Font Size:** Terminal font on VENTUNO Q is bumped up to **18pt–22pt** so the back row can read Claude's output.

---

## 10. Resetting Between Sessions

To reset the Google TV back to its stock, ad-filled state between training cohorts, save this as `scripts/reset_tv.sh`:

```bash
#!/usr/bin/env bash
# Re-enable stock Google TV launcher and common telemetry packages
adb shell pm enable com.google.android.apps.tv.launcherx
adb shell pm enable com.google.android.tungsten.setupwraith
# Uninstall custom demo launcher if installed
# adb uninstall com.yourdemo.customlauncher
adb reboot
echo "Google TV rebooting to stock state..."
```