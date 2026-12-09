<div align="center">

# Antigravity Guard

[简体中文](./README.md) · **English**

**A Minimal Pure-Black OLED Floating HUD & Proxy Channel Guardian for Antigravity**  
Auto Channel Health Check · Seamless Region Failover · ~650 KB Single-File Native App · Live Self-Update

[![Release](https://img.shields.io/github/v/release/lanmomo001/antigravity-guard?style=flat-square&color=3DDC84&label=Latest%20Release)](https://github.com/lanmomo001/antigravity-guard/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0A84FF?style=flat-square)](https://github.com/lanmomo001/antigravity-guard/releases/latest)
[![Size](https://img.shields.io/badge/Single%20EXE-~650%20KB-1C1C1E?style=flat-square)](https://github.com/lanmomo001/antigravity-guard/releases/latest)
[![Update](https://img.shields.io/badge/Self--Update-SHA--256%20Verified-FF9F0A?style=flat-square)](https://github.com/lanmomo001/antigravity-guard/releases/latest)

[Download Latest (GitHub)](https://github.com/lanmomo001/antigravity-guard/releases/latest/download/AntigravityGuard.exe) · [China Mirror Download](https://ghfast.top/https://github.com/lanmomo001/antigravity-guard/releases/latest/download/AntigravityGuard.exe) · [Release Notes](https://github.com/lanmomo001/antigravity-guard/releases)

</div>

---

## Preview

<div align="center">
  <img src="./docs/images/hud-showcase.png" alt="Antigravity Guard OLED Floating HUD Preview" width="100%" />
</div>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./docs/images/settings-display.png" alt="Display & Appearance Settings" width="100%" /><br />
      <sub><b>Display & Appearance</b> · Dual HUD modes, pure capsule / flat dock styles & live edge-gap slider</sub>
    </td>
    <td align="center" width="50%">
      <img src="./docs/images/settings-proxy.png" alt="Proxy & Subscription Settings" width="100%" /><br />
      <sub><b>Proxy & Subscriptions</b> · Zero-config client discovery, FlClash multi-profile switcher & routing check</sub>
    </td>
  </tr>
</table>

> The floating OLED HUD and dark settings center visual language is inspired by [jazzenchen/agent-hud-open](https://github.com/jazzenchen/agent-hud-open). See [Acknowledgements & Design Credits](#acknowledgements--design-credits) below.

---

## Why Antigravity Guard?

When running Antigravity behind proxies, it is common to run into **`HTTP 400: User location is not supported for the API use`**, nodes drifting into restricted regions, latency spikes, or the background Go language server bypassing your proxy port.

**Antigravity Guard** packs live proxy channel monitoring, restricted-region filtering, automatic failover switching, and a pure-black floating desktop HUD into a single **~650 KB native Windows executable**—zero configuration required, keeping Antigravity continuously routed through low-latency, supported regions.

---

## Key Features

### 1. Pure-Black OLED Floating HUD · Butter-Smooth Interaction
- **Two Switchable HUD Modes**: **Side Ring Capsule** (default—choose between pure rounded capsule with configurable `0–24 px` edge gap or flush flat-edge dock) and **Top Dynamic Notch**.
- **Magnetic Edge-Rail Dragging**: Drag the resting pill or the expanded panel header to snap smoothly onto any of the four screen edges across multi-monitor setups, without unwanted orientation flipping.
- **At-a-Glance Resting State**: Displays active node short name, live latency (`ms`) color-coded green / amber / red, and healthy node count while collapsed; expands smoothly on hover or click using a fixed canvas + native Win32 click-through regions (zero window-resize twitch).
- **24-Cycle Heartbeat & Live Node Picker**: Visualizes recent check history and uptime rate, with concurrent node probing and 1-click manual node switching right inside the HUD.

### 2. Zero-Config Multi-Client Discovery · Isolated Proxy Core
- **Auto-Detects Local Proxy Clients**: Scans and supports **FlClash** (including all profiles under `profiles\*.yaml` with a 1-click dropdown switcher), **Nano**, **Clash Verge Rev**, **Clash Verge**, **Mihomo Party**, **Clash Nyanpasu**, and **Clash for Windows**—plus direct Clash subscription URLs, local `.yaml` import, or external port monitoring.
- **Full Modern Clash YAML Compatibility**: Indentation-aware parser supporting column-0 `- ` items, alphabetically sorted keys (e.g., VLESS / Reality `client-fingerprint` before `name`), and mixed block/flow formats.
- **Isolated `mihomo` Core (`:7899`)**: Runs independently without altering your Windows system proxy or interfering with other apps; automatically fetches a lightweight engine on clean PCs or runs offline from an exported portable bundle.

### 3. Smart Channel Guard & Antigravity Process Integration
- **Automatic Region Protection**: Filters restricted regions and excludes HK / MO / TW by default (can be toggled on in *Settings → Guard & Patrol*), seamlessly failing over to low-latency JP / SG / KR / US nodes whenever a channel degrades.
- **Live TCP Routing Inspection**: Detects whether Antigravity's `language_server` process is actually routing through `:7899`, with **1-click Restart & Inject** (supporting both standard Antigravity and localized launchers) and a desktop shortcut generator.

### 4. Instant Launch · Portable Export · Live Self-Update
- **Ultra-Light Native Footprint**: Built with `.NET Framework 4.8` + in-memory `WebView2` (no Electron bloat)—single `~650 KB` `.exe`, cold start ~1s, warm start ~0.65s.
- **1-Click Portable Packaging**: Export a **Clean Portable ZIP** (strips your private subscription, bundles the `mihomo` engine for sharing) or a **Full Migration ZIP** to clone your setup to another PC.
- **Verified In-Place Online Updates**: Silently checks GitHub Releases in the background via domestic mirrors (`ghfast.top` / `gh-proxy.com`) and direct GitHub fallback, verifies PE header (`MZ`) + `SHA-256` checksum, and atomically self-replaces & restarts with zero leftover files.

---

## Quick Start

1. **Download & Run**
   - Download the latest [AntigravityGuard.exe](https://github.com/lanmomo001/antigravity-guard/releases/latest/download/AntigravityGuard.exe) (or via [China Mirror](https://ghfast.top/https://github.com/lanmomo001/antigravity-guard/releases/latest/download/AntigravityGuard.exe)) and double-click to launch—no installation required.
   - Requirements: Windows 10 / 11 (x64) with Microsoft Edge WebView2 Runtime (pre-installed on Windows 11 and most Windows 10 systems).
2. **Connect Your Nodes**
   - **Existing Proxy Client (FlClash / Nano / Clash Verge, etc.)**: Automatically discovered on startup; switch between multiple FlClash profiles directly inside *Settings → Proxy & Subscriptions*.
   - **Fresh PC (No Proxy Client Installed)**: Open *Settings → Proxy & Subscriptions*, switch to *Subscription URL*, paste your Clash subscription link, and click *Fetch & Start*.
3. **Route Antigravity Through Guard (`:7899`)**
   - If Antigravity is already running outside the guard channel, click **Restart & Route to :7899** in the HUD card, or generate a dedicated desktop launcher shortcut in Settings.

---

## Controls & Shortcuts

| Action | Description |
| --- | --- |
| `Alt + Shift + G` | Global hotkey to toggle / pin the HUD panel anywhere |
| Hover / Click Pill | Expand or pin the detail card (hover-to-expand can be disabled in Settings) |
| Drag Pill or Card Header | Freely drag and magnetically snap to Left / Right / Top / Bottom edges |
| Left-Click Tray Icon | Show / toggle HUD; double-click to open Settings Center |
| Right-Click Tray Icon | Switch HUD mode, check channel now, relaunch Antigravity, or check for updates |

---

## FAQ

<details>
<summary><b>Why does the HUD recommend routing Antigravity to :7899 even when my system proxy (:7890) works?</b></summary>

Antigravity Guard hosts an isolated `mihomo` core on `127.0.0.1:7899`. Routing Antigravity through `:7899` enables **automatic zero-touch failover** whenever a node fails or hits region restrictions, and makes manual node clicks in the HUD take effect immediately for Antigravity without touching your other apps.

</details>

<details>
<summary><b>How can I share this app with a friend without exposing my private subscription?</b></summary>

Go to **Settings → General & Portable** and click **Export Clean Portable Package**. It bundles `AntigravityGuard.exe` together with the `mihomo` engine while stripping your private subscriptions. Your friend can unzip, double-click, auto-detect their own local proxy client, and still receive future online updates.

</details>

<details>
<summary><b>Do online updates work reliably in mainland China?</b></summary>

Yes. The built-in updater tries **China mirrors (`ghfast.top` → `gh-proxy.com`) → GitHub direct → local guard proxy** automatically, then verifies the `SHA-256` hash before performing an atomic in-place upgrade.

</details>

---

## Acknowledgements & Design Credits

- **[jazzenchen/agent-hud-open](https://github.com/jazzenchen/agent-hud-open)**: The pure-black OLED floating HUD aesthetic, dual notch/dock interaction concepts, Windows fixed-canvas anti-jitter approach, and dark Apple-style settings layout are deeply inspired by `agent-hud-open`. Huge thanks to the author for their great open-source design!
- **[MetaCubeX/mihomo](https://github.com/MetaCubeX/mihomo)**: Powers the lightweight isolated proxy core.

---

<div align="center">

<sub>Built for clean, reliable Antigravity workflows · Pure OLED Dark UI</sub>

</div>
