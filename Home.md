# AnagataSentinel

Desktop security monitoring application built with [Wails v2](https://wails.io/) — Go backend + Svelte 5 frontend in a native WebView.

---

## Features

| Feature | Description |
|---------|-------------|
| Network Monitoring | Real-time traffic analysis and stats |
| System Resources | CPU, Memory, Disk monitoring |
| Security Alerts | Threat detection and notifications |
| Dark/Light Mode | Theme toggle with system preference detection |
| Auto-Updater | Check, download, and apply updates from GitHub releases |
| Multi-language | English + Indonesian (EN/ID) |
| Encrypted Database | SQLite with encryption via `gosqlite.org/vfs/crypto` |

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Language | Go 1.27 |
| Frontend | Svelte 5 + Tailwind CSS v4 |
| Desktop | Wails v2.15 (WebView2) |
| Database | Encrypted SQLite |
| CI/CD | Jenkins (Windows agent) |
| Testing | Go `testing` + Vitest (102 tests) |
| Build | `wails build` → single `.exe` |

---

## Quick Start

```bash
# Install dependencies
make install

# Development mode (hot-reload)
make dev

# Production build
make build
```

---

## Documentation

| Page | Description |
|------|-------------|
| [Architecture](Architecture) | Project structure, data flow, config |
| [Development](Development) | Prerequisites, commands, code conventions |
| [CI/CD Pipeline](CI-CD-Pipeline) | Jenkins pipeline stages, webhook |
| [Jenkins Setup](Jenkins-Setup) | Server, agent, firewall config |
| [Auto Updater](Auto-Updater) | Update flow, API, events |

---

## Project Info

| Field | Value |
|-------|-------|
| Repository | [github.com/evelinix/anagata](https://github.com/evelinix/anagata) |
| Jenkins | [jenkins.jmediatech.online](https://jenkins.jmediatech.online) |
| Version | 0.1.0 |
| License | — |
