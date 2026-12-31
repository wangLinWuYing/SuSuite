# SuSuite (1 + 4)

**Free, open-source, local-first personal productivity ecosystem for macOS — 1 project workbench hub + 4 focused native Swift companions.**

Website & Live Playground: https://wanglinwuying.github.io/SuSuite/ · [中文说明](README.md) · [Design Spec](DESIGN.md) · [Local Protocol v2.2](PROTOCOL.md) · [Privacy Whitepaper](PRIVACY.md) · [Security](SECURITY.md)

SuSuite is built for everyday writers, knowledge workers, and multi-project professionals who want calm, dependable desktop tools without subscriptions, forced accounts, or cloud lock-in. Every app works cleanly on its own and connects locally via URL schemes, `DistributedNotificationCenter`, and `0o600` read-only snapshots with zero background daemons.

---

## The 1 + 4 Family

### Hub

| App | Mineral Glaze | What It Does | Latest Release |
| --- | --- | --- | --- |
| **[Personal Workbench](https://github.com/wangLinWuYing/personal-workbench)** | Indigo `#2B5B78` | Group scattered folders, assets, apps, and web links into projects; resume yesterday's workspace and saved macOS window layouts in one click; curate seven-day portfolios as offline porcelain HTML or plain-chat weekly updates. Tauri 2 + React + Rust + SQLite (macOS + Windows CI/builds). | [v0.16.0](https://github.com/wangLinWuYing/personal-workbench/releases/latest) |

### Four Native macOS Companions (Zero Third-Party Dependencies)

| App | Mineral Glaze | What It Does | Latest Release |
| --- | --- | --- | --- |
| **[ClipStack](https://github.com/wangLinWuYing/ClipStack)** | Ultramarine `#1D6FE2` | Clipboard history (list & card-grid), offline Vision OCR, one-click auto-privacy mosaic (phones/emails/IDs/prices/API keys), arrows, numbered step badges, 3:4 & 2.35:1 framing, vertical/horizontal screenshot stitching, Touch ID vault, and reusable info cards with iCloud folder sync. | [v2.5.0](https://github.com/wangLinWuYing/ClipStack/releases/latest) |
| **[CalendarTodo](https://github.com/wangLinWuYing/CalendarTodo)** | Persimmon `#DF6B27` | Screen-edge calendar & todo sidebar synced natively with Apple Calendar and Reminders; lunar/solar terms & statutory holiday badges; 3-day polite free-slot copy; shield-join meeting privacy; plain-chat daily report; evening roll-to-9AM; 4 synthesized soundscapes & porcelain desktop widgets. | [v3.5.0](https://github.com/wangLinWuYing/CalendarTodo/releases/latest) |
| **[MarkWrite](https://github.com/wangLinWuYing/MarkWrite)** | Vermilion `#C83C2E` | Folder-as-a-book long-form Chinese & Markdown writing studio (battle-tested across 250,000+ words of real novels): warm porcelain paper mode, character/worldbuilding cards, local chapter snapshot time-machine, manuscript health check & auto-fix, 4-glaze inline WeChat copy with footnote refs, offline speech proofreading, 3:4 carousel / quote bookmark / Ex Libris cards, Word/PDF & 4-glaze cover EPUB. | [v4.8.0](https://github.com/wangLinWuYing/MarkWrite/releases/latest) |
| **[ActivityLogger](https://github.com/wangLinWuYing/ActivityLogger)** | Pine Jade `#1E8C76` | Offline, keychain AES-GCM encrypted personal focus & time ledger: zero-permission foreground focus default (no keystroke logging required), 2-hour golden flow window discovery, 52-week heatmap, gentle daily focus goal bar, and 4-card narrative porcelain review PNGs. | [v3.5.0](https://github.com/wangLinWuYing/ActivityLogger/releases/latest) |

---

## Install

Download signed/ad-hoc `.dmg` or `.zip` builds directly from each repository's GitHub Releases, or install the entire 1 + 4 suite via Homebrew:

```bash
brew tap wangLinWuYing/tap
brew install --cask wangLinWuYing/tap/personal-workbench
brew install --cask wangLinWuYing/tap/clipstack
brew install --cask wangLinWuYing/tap/calendartodo
brew install --cask wangLinWuYing/tap/markwrite
brew install --cask wangLinWuYing/tap/activitylogger
```

**First-time macOS Gatekeeper notice:** Because SuSuite is free, community-maintained open-source software without a commercial Apple Developer ID certificate, right-click the app in `/Applications` and select **Open** once. Afterward it launches normally on double-click.

---

## Core Principles

1. **MIT Open Source, Free Forever** — No trials, no pro tiers, no telemetry.
2. **Local-First by Architecture** — Files, drafts, clipboard entries, and focus logs stay on your machine. Multi-Mac sync is optional via your own iCloud Drive folder (`SuSuite/`).
3. **Calm Defaults, Power When Needed** — Everyday actions sit cleanly on screen; advanced developer/geek options stay tucked in Settings.
4. **Zero Background Daemons** — Cross-app handoffs run strictly through native OS mechanisms and only when you enable them.
