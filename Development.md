# Development

## Prerequisites

- Go 1.27+
- Node.js 24+
- pnpm
- Wails CLI v2.15

## Quick Start

```bash
# Install frontend dependencies
make install

# Start development mode (hot-reload)
make dev

# Build production binary
make build
```

## Available Commands

| Command | Description |
|---------|-------------|
| `wails dev` | Full dev mode with hot-reload |
| `wails build` | Production build to `build/bin/` |
| `make install` | Install frontend deps |
| `make build` | Production build via Makefile |
| `make lint` | Format + vet Go code |
| `make check` | Lint + build + svelte-check |
| `make test` | Run all tests (Go + frontend) |
| `cd frontend && pnpm lint` | ESLint frontend |
| `cd frontend && pnpm format` | Prettier format frontend |
| `go test ./internal/...` | Run Go tests |
| `cd frontend && pnpm test` | Run Vitest (102 tests) |

## Code Conventions

### Go
- Use `slog.Info`/`slog.Error` with structured fields, never `log.Println`
- Always use `config.Get()` after initial load
- Run `go vet ./...` before committing

### Svelte 5
- Use `$state()` runes, not the older `let` reactive syntax
- Tailwind CSS v4 via `@theme` in `style.css` (no `tailwind.config.js`)
- All npm packages are devDependencies — nothing runs at runtime

### Testing
- Go: `go test ./internal/...` (9 packages)
- Frontend: `pnpm test` (102 tests via Vitest + @testing-library/svelte)
- Run `make check` for full validation

## IDE Setup

- VS Code with Svelte extension
- Go extension
- Tailwind CSS IntelliSense
