**English** | [Русский](README.ru.md)

<div align="center">
  <h1 style="border-bottom: none">NetPortal</h1>
  <p>Open-source multi-engine tunneling and DPI-bypass client for Windows, Linux (Wayland / X11), and Android.</p>
  <p>
    <img src="https://img.shields.io/badge/Core-Go_%2B_Wails_v2-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go + Wails v2" />
    <img src="https://img.shields.io/badge/UI-Angular_21-DD0031?style=for-the-badge&logo=angular&logoColor=white" alt="Angular 21" />
    <a href="./docs/ROADMAP.md"><img src="https://img.shields.io/badge/Roadmap-Phase_2-0969da?style=for-the-badge" alt="Roadmap" /></a>
    <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-2ea44f?style=for-the-badge" alt="MIT License" /></a>
  </p>
  <p>
    <a href="#overview">Overview</a> •
    <a href="#supported-protocols--engines">Protocols</a> •
    <a href="#architecture-overview">Architecture</a> •
    <a href="#development-status">Status</a>
  </p>
</div>

## Overview

**NetPortal** is an open-source multi-engine tunneling and DPI-bypass client for **Windows**, **Linux (Wayland / X11)**, and **Android** (with architecture prepared for macOS and iOS).

NetPortal separates **Node Inventory** from **Routing Policies** instead of locking server selection behind an active connection or forcing default split-routing:
- **Zero Hidden Defaults**: Connecting a single tunnel or engine routes exactly what you configured, without silent third-party overrides.
- **Pre-Connect Probing**: Parse subscriptions and configs on import, inspect all endpoints, and run TCP/TLS or no-TUN real-delay URL-tests before connecting.
- **Visual Routing Constructor**: Compose ordered rules by domain, domain suffix, keyword/regex, external IP/domain lists, CIDR subnets/IP pools, ports/protocols, and desktop processes or installed apps (including Android package names).
- **Cross-Protocol Sticky-Primary Fallback**: Pin a primary node for IP stability (e.g., for AI services) and define ordered cross-protocol backups (e.g., `VLESS DE -> VLESS NL -> Psiphon -> WARP AWG 3.1`) that trigger only on healthcheck failure.

## Supported Protocols & Engines

| Category | Technologies |
| :--- | :--- |
| **Tunnel & VPN** | AmneziaWG 2.0 / 3.0 / 3.1 (`amneziawg-go/v3`), WireGuard, MASQUE (RFC 9484 CONNECT-IP) |
| **Proxy Cores** | `sing-box` / `mihomo` (VLESS + Reality/Vision/XHTTP, VMess, Trojan, Hysteria2, TUIC, Shadowsocks, SOCKS5/HTTP) |
| **Built-in Generators & Networks** | Cloudflare WARP (AWG 2/3/3.1 & MASQUE) + clean endpoint scanner, Psiphon (`psiphon-tunnel-core` standalone & chained) |
| **DPI Bypass** | ByeDPI (`ciadpi` rootless user-space SOCKS5 across Android/Desktop), Zapret (`winws` / `nfqws` + `nftables` on Desktop) |
| **Smart Hosts & DNS** | Atomic hosts patcher, local HTTP CONNECT proxy, encrypted DNS (DoH/DoT/DoQ), anti-captcha probing |

## Architecture Overview

```mermaid
flowchart TB
  UI["Shared Responsive Web UI (ui/ — Angular 21 + Signals)"]
  UI -->|"Desktop (Wails v2 / --web)"| Daemon["Privileged netportal-daemon (Win Service / systemd / pkexec)"]
  UI -->|"Android (Kotlin WebView + Bridge)"| Android["Rootless VpnService + TUN (netportal-core.aar + ciadpi)"]
  Daemon --> Core["Unified Go Core (core/ — parser, probe, router, warp, engines)"]
  Android --> Core
```

## Repository Layout

- `core/` - Unified Go multi-engine library, subscription parsers, pre-connect prober, routing constructor compiler, WARP generator, privileged desktop daemon, and `gomobile` bindings.
- `ui/` - Single responsive modular Angular 21 + TypeScript + Modular SCSS web interface (`src/app/{core,layout,shared,pages}`) for Desktop, Android, Android TV, and browser `--web` mode.
- `desktop/` - Thin Go + Wails v2 desktop shell (Windows NSIS/Portable, Linux WebKit2GTK 4.1 with Wayland DMA-BUF mitigation, system tray).
- `android/` - Thin Kotlin shell (`VpnService`, `WebViewAssetLoader`, Quick Settings Tile, `libciadpi.so`).
- `ios/` - Reserved directory for future `NEPacketTunnelProvider` + `WKWebView` wrapper.
- `docs/` - Vision, architecture, roadmap, design system, and ADRs.
- `.agents/` - AI coding agent instructions and domain skills.

## Development Status

**Phase 0 (Foundation)** and **Phase 1 baseline (Design System & Modular Angular 21 UI in `ui/`)** are complete. Next milestone: **Phase 2 (Go Core, Privileged Daemon, Desktop Wails v2 & Android VpnService)**. See [docs/ROADMAP.md](./docs/ROADMAP.md) for the milestone plan.

## License

MIT License (c) 2026 NetWorkClub.
