# CI/CD Pipeline

## Overview

AnagataSentinel uses **Jenkins** for CI/CD, running on a Windows agent (required for Wails/WebView2 builds).

## Pipeline Stages

```
Checkout → Install → Build Frontend → Lint → Test → Build → Package
```

| Stage | Command | Description |
|-------|---------|-------------|
| Checkout | `git clone` | Clone from GitHub |
| Install | `pnpm install --frozen-lockfile` | Install frontend dependencies |
| Build Frontend | `pnpm build` | Build Svelte app → `frontend/dist/` |
| Go Lint | `go vet ./...` | Static analysis |
| Frontend Lint | `pnpm lint` | ESLint check |
| Go Test | `go test ./internal/... -v` | 9 Go packages |
| Frontend Test | `pnpm test -- --run` | 102 Vitest tests |
| Build | `wails build` | Compile Go + embed frontend |
| Package | `archiveArtifacts` | Archive `.exe` to Jenkins |

## Webhook Trigger

- **URL**: `https://jenkins.jmediatech.online/generic-webhook-trigger/invoke?token=sentinel-token`
- **Events**: Push to `main` branch only
- **Plugin**: Generic Webhook Trigger v2.4.3

## Jenkins Agent

- **Node**: `windows-agent` (label: `windows`)
- **Java**: JDK 21 (`C:\Program Files\Java\jdk-21.0.12`)
- **WorkDir**: `D:\dev\etc\agents\jenkins`

## Credentials

| ID | Type | Purpose |
|----|------|---------|
| `github-pat` | Username/Password | GitHub checkout |

## Notes

- Agent must be online to run builds
- Windows-only: Wails requires WebView2 (Windows only)
- `wailsjs/` bindings are committed to git to avoid chicken-and-egg issue with `pnpm build`
