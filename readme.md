# DeskPulse

**Turn any Android phone or tablet into a live, customizable desk display and wireless control deck for your Windows PC.**

DeskPulse pairs a native **Windows (.NET 8 WPF)** background host with an **Android** desk-display companion app over local Wi-Fi (with automatic LAN discovery) or optional off-network internet sync.

## Features

- **Real-Time PC Telemetry:** Live 1-second streaming of CPU load & temperature, RAM usage, GPU load/temperature/VRAM, and network upload/download speeds.
- **System & Storage Manager:** Monitor the top 20 running processes with remote kill support, fixed-drive usage, top folder sizes, and one-tap remote folder/file opening.
- **Universal Media & Volume Controls:** Track and control Spotify, YouTube/browsers, VLC, and local players via Windows GSMTC with album art, plus master system volume and mute controls.
- **Multi-AI Token & Quota Tracker:** Monitor real usage and daily limits across Google Gemini (API & local CLI logs), OpenAI, Anthropic Claude, OpenRouter, DeepSeek, Groq, Ollama, and LM Studio.
- **Remote Android Display Studio:** Customize layout presets (`originos_glass`, `amoled_minimal`, `cyber_sensor_panel`, `material_split`, `retro_desk`), accent colors, glass blur, wallpapers, clock/date themes, pinned PC apps, sticky notes, and `.ics` calendar feeds directly from Windows.
- **PC Power Actions:** Trigger Lock, Sleep, Shutdown, Restart, and full-screen Screenshots from your desk display.
- **Seamless Connectivity & Security:** Automatic mDNS + UDP LAN discovery, QR code and 6-digit PIN pairing, optional Cloudflare Quick Tunnel / Tailscale / `wss://` relay failover, and optional AES-256-GCM end-to-end frame encryption.

## Downloads

Grab the latest builds from the **Releases** section of this repository:

| Platform | File | Requirements |
| :--- | :--- | :--- |
| **Windows (Host)** | `DeskPulseHost-win-x64-portable.zip` | Windows 10 / 11 (x64) — portable, no installer required |
| **Android (Display)** | `DeskPulse.apk` | Android 8.0+ |
##SCREENSHOTS
<img width="1451" height="1001" alt="image" src="https://github.com/user-attachments/assets/6f7b2958-5a56-4557-afa0-630d4d7d0293" />
<img width="1600" height="722" alt="image" src="https://github.com/user-attachments/assets/f7aef7bf-85ad-4c29-a832-e061d824f885" />
<img width="1600" height="722" alt="image" src="https://github.com/user-attachments/assets/e63d62c4-325d-4f73-917c-c449f1497d2b" />
<img width="1600" height="722" alt="image" src="https://github.com/user-attachments/assets/7b569d06-3d24-4245-8310-8b98ddcfbdab" />

## Quick Start

### 1. Windows Host
1. Download and extract `DeskPulseHost-win-x64-portable.zip` to any folder on your PC.
2. Double-click `Launch_DeskPulse.bat` or `DeskPulseHost.exe` (or `run_deskpulse.bat` if running from source).
3. DeskPulse Host runs in your Windows System Tray and starts automatically with Windows (toggleable in the top bar).

### 2. Android Display App
1. Download and install `DeskPulse.apk` on your Android phone or tablet (allow "Install unknown apps" if prompted).
2. Make sure your PC and Android device are on the same Wi-Fi network.
3. Open **DeskPulse** on Android and scan the **QR code** shown in DeskPulse Host (or enter the **6-digit PIN**).

### 3. Optional Off-LAN Internet Sync
In **Overview & Pairing → Connectivity & Security Settings**, choose:
- **Cloudflare Quick Tunnel (`cloudflared`)** for instant remote `wss://` access,
- **Tailscale** (`wss://<your-pc>.tailnet.ts.net/ws`), or
- **Custom Relay** (must use `wss://`).

## Notes & Tips

- **CPU Package Temperatures:** On some motherboards, Windows restricts ring-0 hardware sensor access for non-admin apps. Run `DeskPulseHost.exe` as Administrator if CPU package temperatures show `N/A`.
- **Firewall:** Allow `DeskPulseHost.exe` on Private networks when prompted by Windows Defender Firewall so ports `51820` (WebSocket/HTTP) and `51821` (UDP discovery) stay reachable on LAN.
- **Privacy & Security:** API keys are stored locally using Windows DPAPI encryption (`%AppData%\DeskPulseHost\config.json`). Enable **E2E Frame Encryption (AES-256-GCM)** on both Windows and Android if you want encrypted WebSocket frames in addition to TLS.
- download
- https://github.com/LGM356/deskpluse/releases/tag/v1.0.0
