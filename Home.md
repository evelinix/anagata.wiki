# AnagataSentinel

Desktop security monitoring application built with [Wails v2](https://wails.io/) — Go backend + Svelte 5 frontend in a native WebView.

## Features

- Real-time network traffic monitoring
- System resource monitoring (CPU, Memory, Disk)
- Security alerts and notifications
- Dark/Light mode toggle
- Auto-updater with download & prompt
- Multi-language support (EN + ID)

## Quick Links

- [Getting Started](Home#quick-start)
- [Architecture](Architecture)
- [Development](Development)
- [CI/CD Pipeline](CI-CD-Pipeline)
- [Auto Updater](Auto-Updater)
- [Jenkins Setup](Jenkins-Setup)

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Go 1.27 |
| Frontend | Svelte 5, Tailwind CSS v4 |
| Desktop | Wails v2.15 |
| Database | Encrypted SQLite |
| CI/CD | Jenkins (Windows agent) |
| Testing | Go testing + Vitest |
