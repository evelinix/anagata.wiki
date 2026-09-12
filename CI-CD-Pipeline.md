# CI/CD Pipeline

## Overview

AnagataSentinel uses **Jenkins** for CI/CD, running on a Windows agent (required for Wails/WebView2 builds).

## Pipeline Stages

```
Checkout → Install → Build Frontend → Lint → Test → Build → Package → Release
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
| Release | GitHub API | Create release + upload `.exe` (tag only) |

## Triggers

| Trigger | Condition | Action |
|---------|-----------|--------|
| Webhook | Push to `main` | Build + Test |
| Webhook | Push tag `v*` | Build + Test + Release |
| Manual | Jenkins UI | Build only |

## Release Automation

When a tag matching `v*` is pushed:

```bash
git tag v0.2.0
git push origin v0.2.0
```

Pipeline will:
1. Build and test the code
2. Create GitHub Release with tag name
3. Upload `AnagataSentinel.exe` as release asset

Release URL: `https://github.com/evelinix/anagata/releases`

## Webhook

- **URL**: `https://jenkins.jmediatech.online/generic-webhook-trigger/invoke?token=sentinel-token`
- **Plugin**: Generic Webhook Trigger v2.4.3

## Jenkins Agent

- **Node**: `windows-agent` (label: `windows`)
- **Java**: JDK 21 (`C:\Program Files\Java\jdk-21.0.12`)
- **WorkDir**: `D:\dev\etc\agents\jenkins`

## Credentials

| ID | Type | Purpose |
|----|------|---------|
| `github-pat` | Username/Password | GitHub checkout + release API |

## Notes

- Agent must be online to run builds
- Windows-only: Wails requires WebView2 (Windows only)
- `wailsjs/` bindings are committed to git to avoid chicken-and-egg issue
