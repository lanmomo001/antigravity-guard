<div align="center">

# Antigravity Guard · Antigravity 守护

**简体中文** · [English](./README.en.md)

**专为 Antigravity 打造的极简纯黑 OLED 桌面悬浮守护面板**  
自动检测通道可用性 · 地区受限无感切换节点 · 单文件 650 KB 秒开 · 支持在线热更新

[![Release](https://img.shields.io/github/v/release/lanmomo001/antigravity-guard?style=flat-square&color=3DDC84&label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC)](https://github.com/lanmomo001/antigravity-guard/releases/latest)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0A84FF?style=flat-square)](https://github.com/lanmomo001/antigravity-guard/releases/latest)
[![Size](https://img.shields.io/badge/%E5%8D%95%E6%96%87%E4%BB%B6%E4%BD%93%E7%A7%AF-~650%20KB-1C1C1E?style=flat-square)](https://github.com/lanmomo001/antigravity-guard/releases/latest)
[![Update](https://img.shields.io/badge/%E5%9C%A8%E7%BA%BF%E7%83%AD%E6%9B%B4%E6%96%B0-SHA--256%20%E6%A0%A1%E9%AA%8C-FF9F0A?style=flat-square)](https://github.com/lanmomo001/antigravity-guard/releases/latest)

[立即下载最新版本（GitHub）](https://github.com/lanmomo001/antigravity-guard/releases/latest/download/AntigravityGuard.exe) · [国内镜像加速下载](https://ghfast.top/https://github.com/lanmomo001/antigravity-guard/releases/latest/download/AntigravityGuard.exe) · [查看更新日志](https://github.com/lanmomo001/antigravity-guard/releases)

</div>

---

## 界面预览

<div align="center">
  <img src="./docs/images/hud-showcase.png" alt="Antigravity 守护 OLED 悬浮 HUD 预览" width="100%" />
</div>

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./docs/images/settings-display.png" alt="显示与外观设置" width="100%" /><br />
      <sub><b>显示与外观</b> · 双形态切换、纯圆角胶囊 / 直角咬边与实时边距预览</sub>
    </td>
    <td align="center" width="50%">
      <img src="./docs/images/settings-proxy.png" alt="代理与订阅设置" width="100%" /><br />
      <sub><b>代理与订阅</b> · 多客户端零配置识别、FlClash 多订阅下拉切换与进程联动</sub>
    </td>
  </tr>
</table>

> 悬浮 HUD 与深色设置中心的视觉语言和交互灵感参考自开源项目 [jazzenchen/agent-hud-open](https://github.com/jazzenchen/agent-hud-open)，详见下方 [致谢与设计灵感](#致谢与设计灵感)。

---

## 为什么需要 Antigravity 守护？

使用 Antigravity 时经常遇到 **`HTTP 400: User location is not supported for the API use`**、节点突然漂移到受限地区、延迟飙升或后台 Go 服务没走正确代理端口等问题。

**Antigravity 守护** 将代理通道监控、受限地区过滤、自动故障转移与极简桌面悬浮 HUD 整合进一个 **~650 KB 原生 Windows 单文件程序** 中，开箱即用、零配置驻留屏幕边缘，让 Antigravity 始终稳定运行在低延迟、非受限的优质节点上。

---

## 核心特性

### 1. 纯黑 OLED 悬浮 HUD · 零打扰丝滑交互
- **双形态自由切换**：支持 **侧边光环胶囊**（默认，支持纯圆角胶囊 / 直角贴边，边距 `0–24 px` 逐像素可调）与 **顶部灵动岛**。
- **磁吸轨道拖拽**：按住悬浮球或展开面板标题栏即可拖拽吸附到屏幕四条边（支持多显示器），沿边缘滑动不翻转、不误触。
- **收起态实时状态**：默认不展开即可直观看到当前节点简称、实时延迟（绿 / 黄 / 红自动着色）与可用节点数量；悬停或点击丝滑展开完整面板（固定画布 + Win32 区域穿透，零抖动）。
- **24 轮守护心跳 & 可用节点列表**：可视化展示近期巡检记录与正常率，展开面板即可一键并发测速并点击切换任意可用节点。

### 2. 零配置多客户端识别 · 独立内核隔离托管
- **自动发现本机代理配置**：自动扫描并支持 **FlClash**（完整扫描 `profiles` 多份订阅并支持下拉一键切换）、**Nano**、**Clash Verge Rev**、**Clash Verge**、**Mihomo Party**、**Clash Nyanpasu**、**Clash for Windows**，也支持直接粘贴 Clash 订阅链接、导入本地 `.yaml` 或监测现有代理端口。
- **全面兼容现代 Clash YAML 格式**：内置缩进感知解析器，完美兼容顶格 `- `、字段按字母排序（如 VLESS / Reality `client-fingerprint` 在 `name` 之前）以及流式 / 块式混排配置。
- **独立 `mihomo` 内核托管（`:7899`）**：与系统代理和其他软件完全隔离，不污染全局网络；新电脑若无本地内核，可自动拉取轻量引擎或直接用导出的含引擎便携包离线运行。

### 3. 智能守护巡检 & Antigravity 进程联动
- **自动避开受限地区**：默认自动拦截并排除受限地区及港澳台节点（如需使用港澳台节点，可在「设置 → 守护与巡检」手动开启开关），故障时自动无感切换至低延迟的日 / 新 / 韩 / 美等可用节点。
- **实时检测 Antigravity 真实流量路径**：自动识别后台 `language_server` 进程当前是否接入守护通道 `:7899`，未接入时支持 **一键重启注入接入**（完整兼容原版及汉化启动器 `antigravity-hans.exe`），也可一键生成桌面「Antigravity (守护通道)」快捷方式。

### 4. 极速启动 · 一键便携分发 · 在线热更新
- **原生轻量秒开**：`.NET Framework 4.8` + 内存内联 `WebView2`，无 Electron 体积膨胀，单文件仅约 **650 KB**，冷启动约 1 秒、热启动约 0.65 秒。
- **便携包一键导出**：支持导出「纯净便携包（剔除私人订阅 + 内置 mihomo 引擎）」发给朋友解压即用，或「完整迁移包」同步到自己的另一台电脑。
- **自动在线热更新**：启动后后台静默检查更新，自动通过国内镜像（`ghfast.top` / `gh-proxy.com`）与 GitHub 直连三级兜底下载，经 `MZ` 头 + `SHA-256` 校验后原子热替换并无感重启生效。

---

## 快速开始

1. **下载运行**
   - 直接下载最新版 [AntigravityGuard.exe](https://github.com/lanmomo001/antigravity-guard/releases/latest/download/AntigravityGuard.exe)（国内推荐 [镜像直链](https://ghfast.top/https://github.com/lanmomo001/antigravity-guard/releases/latest/download/AntigravityGuard.exe)），双击即可运行，无需安装。
   - 运行环境：Windows 10 / 11 (x64)，系统自带 Microsoft Edge WebView2 Runtime（Win11 与大多数 Win10 已预装）。
2. **零配置接入**
   - **已安装 FlClash / Nano / Clash Verge 等**：启动后自动识别本机订阅并启动独立内核；如果 FlClash 内有多份订阅，可在「设置 → 代理与订阅」直接下拉切换。
   - **全新裸机（未装任何代理软件）**：打开「设置 → 代理与订阅」，切换至「订阅链接」粘贴 1 条 Clash 订阅点击「拉取并启动」即可。
3. **让 Antigravity 走守护通道**
   - 如果 Antigravity 已经在运行但未走守护通道，直接点击 HUD 卡片中的 **「一键重启接入 :7899」**，或点击「设置 → 代理与订阅 → 桌面快捷方式」生成专用启动图标。

---

## 常用操作与快捷键

| 操作 | 说明 |
| --- | --- |
| `Alt + Shift + G` | 全局快捷键：随时展开 / 收起守护 HUD 面板 |
| 悬停 / 单击悬浮球 | 展开或固定详情面板（可在设置中关闭悬停展开防误触） |
| 按住悬浮球或卡片标题栏拖动 | 自由拖动并磁吸到屏幕左 / 右 / 顶 / 底四条边 |
| 单击托盘图标 | 显示 / 切换 HUD 展开状态；双击托盘图标打开设置中心 |
| 右键托盘图标 | 快捷切换形态、立即检测通道、重启接入 Antigravity、检查在线更新 |

---

## 常见问题

<details>
<summary><b>为什么我已经开了系统代理（如 :7890），面板还是建议接入 :7899？</b></summary>

Antigravity 守护在 `127.0.0.1:7899` 运行独立托管内核，只有将 Antigravity 接入 `:7899` 后，后台巡检发现节点失效或地区受限时才能**自动无感切换节点**，同时你在 HUD 面板里点选切换节点也能立即对 Antigravity 生效，且不会干扰电脑上其他软件的网络配置。

</details>

<details>
<summary><b>把软件发给朋友用，怎么避免泄露自己的订阅链接？</b></summary>

打开 **「设置 → 通用与便携」**，点击 **「导出纯净包…」**。程序会自动打包 `AntigravityGuard.exe` 与独立 `mihomo` 引擎并剔除你的私人订阅，对方解压双击后会自动扫描他自己电脑上的代理配置，并同样享有后续在线自动更新。

</details>

<details>
<summary><b>国内网络能否正常在线更新？</b></summary>

可以。内置更新器会自动按 **国内加速镜像 (`ghfast.top` → `gh-proxy.com`) → GitHub 直连 → 本地守护代理** 顺序尝试，下载后校验 `SHA-256` 哈希再执行原子替换，安全可靠。

</details>

---

## 致谢与设计灵感

- **[jazzenchen/agent-hud-open](https://github.com/jazzenchen/agent-hud-open)**：本项目的纯黑 OLED 悬浮 HUD 视觉设计、灵动岛 / 边缘胶囊双形态、Windows 固定画布零抖动展开思路以及深色 Apple 风格设置中心布局均参考并致敬了 `agent-hud-open`，特此鸣谢原作者的精彩设计与开源分享！
- **[MetaCubeX/mihomo](https://github.com/MetaCubeX/mihomo)**：提供稳定高效的轻量代理内核引擎。

---

<div align="center">

<sub>Built for clean, reliable Antigravity workflows · Pure OLED Dark UI</sub>

</div>
