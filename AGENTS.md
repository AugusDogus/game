# AGENTS.md

## Cursor Cloud specific instructions

### Overview

TypeScript multiplayer game engine monorepo. Uses **Bun** as the sole runtime, package manager, bundler, test runner, and server. No databases, Docker, or external services required.

### Commands

All commands are defined in the root `package.json` and documented in `README.md`:

- `bun dev` — dev server (platformer example, port 3000, hot reload via `--watch`)
- `bun test` — run all tests (560 tests across 32 files)
- `bun lint` — lint with oxlint
- `bun run typecheck` — TypeScript type checking (`tsc --noEmit`)

### Known issues

- **Tick rate mismatch:** The platformer server is configured with `tickRate: 20` (in `examples/platformer/app/src/server.ts`) but the client defaults to 60 TPS (from `DEFAULT_TICK_RATE` in `packages/netcode/src/constants.ts`). This causes a runtime error in the browser: `[NetcodeClient] Tick interval mismatch`. To test the game in-browser, either align the server's `tickRate` to 60 or pass a matching `tickIntervalMs` on the client.
- **Pre-existing lint errors:** `oxlint` reports ~59 errors and ~15 warnings in the current codebase. These are pre-existing.
- **Pre-existing typecheck errors:** `tsc --noEmit` reports ~15 type errors across netcode and example packages. These are pre-existing.

### Architecture notes

- Single-process servers: each example app (platformer, rounds) serves both the HTML/JS client and WebSocket connections on the same port (3000).
- `DEV_MODE=true` environment variable is set automatically by `bun dev` — it auto-starts the game when the first player connects (no lobby wait).
- The `bun --watch` flag provides hot reload; file changes restart the server process automatically.
- Both example apps share port 3000 and cannot run simultaneously.
