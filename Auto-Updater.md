# Auto Updater

## Overview

AnagataSentinel includes a built-in auto-updater that checks GitHub releases, downloads updates, and prompts the user to apply.

## Flow

```
Check for Update → Download Asset → Prompt User → Apply Update → Restart
```

## Backend (`internal/updater/updater.go`)

| Function | Description |
|----------|-------------|
| `CheckForUpdate(currentVersion)` | Check GitHub releases for newer version |
| `DownloadUpdate(asset)` | Download `.exe` asset with progress |
| `GetDownloadedFilePath()` | Get path to downloaded update |
| `ApplyUpdate()` | Replace current binary and restart |

## Frontend (`frontend/src/App.svelte`)

- Modal dialog shows update availability
- Download progress bar
- "Restart Now" / "Later" buttons
- Uses Wails events for real-time updates

## API Methods (exported from `app.go`)

| Method | Description |
|--------|-------------|
| `CheckForUpdate()` | Trigger update check |
| `DownloadUpdate(asset)` | Download selected asset |
| `ApplyUpdate()` | Apply downloaded update |
| `GetPendingRelease()` | Get cached release info |

## Wails Events

| Event | Payload | Description |
|-------|---------|-------------|
| `update:available` | Release JSON | New version found |
| `update:progress` | `{percent, downloaded, total}` | Download progress |
| `update:ready` | File path | Download complete |
| `update:error` | Error message | Something went wrong |

## Icons

- `IconDownload` — Download button
- `IconCheck` — Update success indicator
