[English](README.md) | **Русский**

<div align="center">
  <h1 style="border-bottom: none">NetPortal</h1>
  <p>Открытый мульти-движковый клиент туннелирования и обхода DPI для Windows, Linux (Wayland / X11) и Android.</p>
  <p>
    <img src="https://img.shields.io/badge/Core-Go_%2B_Wails_v2-00ADD8?style=for-the-badge&logo=go&logoColor=white" alt="Go + Wails v2" />
    <img src="https://img.shields.io/badge/UI-Angular_21-DD0031?style=for-the-badge&logo=angular&logoColor=white" alt="Angular 21" />
    <a href="./docs/ROADMAP.md"><img src="https://img.shields.io/badge/Roadmap-Phase_2-0969da?style=for-the-badge" alt="Roadmap" /></a>
    <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-2ea44f?style=for-the-badge" alt="MIT License" /></a>
  </p>
  <p>
    <a href="#обзор">Обзор</a> •
    <a href="#поддерживаемые-протоколы-и-движки">Протоколы</a> •
    <a href="#архитектура">Архитектура</a> •
    <a href="#статус-разработки">Статус</a>
  </p>
</div>

## Обзор

**NetPortal** объединяет VPN, прокси-ядра и инструменты обхода DPI под единым слоем маршрутизации в открытом клиенте для **Windows**, **Linux (Wayland / X11)** и **Android** (архитектура рассчитана на macOS и iOS).

В отличие от клиентов, где выбор серверов открывается только после подключения или навязаны скрытые правила раздельного туннелирования, NetPortal разделяет **Инвентарь нод** и **Конструктор маршрутизации**:
- **Никаких скрытых правил по умолчанию**: при включении одного профиля или движка работает ровно то, что выбрал пользователь.
- **Проверка и выбор до подключения**: подписки и конфиги разбираются сразу при импорте: все ноды видны и доступны для массового или выборочного пинга (TCP/TLS и эфемерный URL-test без поднятия TUN) до подключения.
- **Визуальный конструктор маршрутизации**: упорядоченные правила по доменам, суффиксам, ключевым словам/regex, внешним спискам, IP/CIDR/пулам адресов, портам и процессам/приложениям (включая пакеты Android).
- **Кросс-протокольный Sticky-Primary Fallback**: закрепление основного сервера (стабильный IP без случайных прыжков, например для нейросетей) с упорядоченным межпротокольным резервом (например, `VLESS DE -> VLESS NL -> Psiphon -> WARP AWG 3.1`), который срабатывает только при отказе healthcheck.

## Поддерживаемые протоколы и движки

| Категория | Технологии |
| :--- | :--- |
| **Туннели и VPN** | AmneziaWG 2.0 / 3.0 / 3.1 (`amneziawg-go/v3`), WireGuard, MASQUE (RFC 9484 CONNECT-IP) |
| **Прокси-ядра** | `sing-box` / `mihomo` (VLESS + Reality/Vision/XHTTP, VMess, Trojan, Hysteria2, TUIC, Shadowsocks, SOCKS5/HTTP) |
| **Генераторы и сети** | Cloudflare WARP (AWG 2/3/3.1 и MASQUE) + сканер чистых эндпоинтов, Psiphon (`psiphon-tunnel-core` отдельно и в цепочках) |
| **DPI-обход** | ByeDPI (`ciadpi` user-space SOCKS5 без root для Android и Desktop), Zapret (`winws` / `nfqws` + `nftables` для Desktop) |
| **Smart Hosts и DNS** | Атомарное управление hosts, локальный HTTP CONNECT прокси, DoH/DoT/DoQ и антибот-проверка |

## Архитектура

```mermaid
flowchart TB
  UI["Единый Web UI (ui/ — Angular 21 + Signals)"]
  UI -->|"Desktop (Wails v2 / --web)"| Daemon["Демон netportal-daemon (Win Service / systemd / pkexec)"]
  UI -->|"Android (Kotlin WebView + Bridge)"| Android["Rootless VpnService + TUN (netportal-core.aar + ciadpi)"]
  Daemon --> Core["Единое Go-ядро (core/ — parser, probe, router, warp, engines)"]
  Android --> Core
```

## Структура репозитория

- `core/` - единое Go-ядро, парсеры подписок, пре-коннект пингер, компилятор правил маршрутизации, генератор WARP, привилегированный демон и биндинги `gomobile`.
- `ui/` - единый адаптивный модульный интерфейс на Angular 21 (Standalone + Signals + Zoneless) и TypeScript/SCSS (`src/app/{core,layout,shared,pages}`) для Desktop, Android и браузерного режима `--web`.
- `desktop/` - тонкая desktop-оболочка на Go + Wails v2 (Windows NSIS/Portable, Linux WebKit2GTK 4.1 с обходом проблем Wayland DMA-BUF, трей).
- `android/` - тонкая Kotlin-оболочка (`VpnService` без root, `WebViewAssetLoader`, Quick Settings Tile, `libciadpi.so`).
- `ios/` - зарезервировано под будущую оболочку `NEPacketTunnelProvider` + `WKWebView`.
- `docs/` - видение продукта, архитектура, роадмап, дизайн-система и ADR.
- `.agents/` - инструкции и проектные скиллы для AI-агентов.

## Статус разработки

**Фаза 0 (Фундамент)** и **базовый этап Фазы 1 (Дизайн-система и модульный интерфейс Angular 21 в `ui/`)** завершены. Следующий этап: **Фаза 2 (Go-ядро, системный демон, Desktop Wails v2 и Android VpnService)**. План этапов зафиксирован в [docs/ROADMAP.md](./docs/ROADMAP.md).

## Лицензия

MIT License (c) 2026 NetWorkClub.
