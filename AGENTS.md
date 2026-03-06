# AGENTS.md

## Cursor Cloud specific instructions

### Overview

TypeScript multiplayer game engine **Bun workspace monorepo**. Bun is the sole runtime, package manager, bundler, test runner, and server. No databases, Docker, or external services required.

### Monorepo structure

| Package | Path | Description |
|---------|------|-------------|
| `@game/netcode` | `packages/netcode/` | Core networking layer (bulk of tests: 17 test files) |
| `@game/physics2d` | `packages/physics2d/` | 2D physics / raycast character controller |
| `@game/platformer` | `packages/platformer/` | Platformer genre helpers (movement, jump) |
| `@game/renderer` | `packages/renderer/` | PixiJS rendering infrastructure |
| `@game/example-rounds` | `examples/rounds/` | Rounds game logic (1v1 shooter, actively developed) |
| `@game/rounds-app` | `examples/rounds/app/` | Rounds full-stack app (Bun server + React client) |
| `@game/example-platformer` | `examples/platformer/` | Platformer game logic |
| `@game/platformer-app` | `examples/platformer/app/` | Platformer full-stack app |

### Running services

Both example apps serve HTTP + WebSocket on **port 3000** — they cannot run simultaneously.

**Rounds app** (actively developed, 60 TPS — works correctly):
```bash
cd examples/rounds/app && bun dev
```

**Platformer app** (has pre-existing tick rate mismatch — see known issues):
```bash
bun dev   # or: cd examples/platformer/app && bun dev
```

The root `bun dev` starts the platformer, not rounds. To run the rounds app use the `cd` command above.

### Commands (root level)

Defined in root `package.json` and documented in `README.md`:

- `bun test` — run all 560 tests across 32 files (all packages)
- `bun lint` — lint with oxlint
- `bun run typecheck` — TypeScript type checking (`tsc --noEmit`)

### Known issues

- **Platformer tick rate mismatch:** The platformer server is configured with `tickRate: 20` (`examples/platformer/app/src/server.ts`) but the netcode client defaults to 60 TPS (`DEFAULT_TICK_RATE` in `packages/netcode/src/constants.ts`). This throws a runtime error in the browser. The rounds app uses `tickRate: 60` and works correctly.
- **Pre-existing lint errors:** `oxlint` reports ~59 errors and ~15 warnings.
- **Pre-existing typecheck errors:** `tsc --noEmit` reports ~15 type errors.

### Dev notes

- `DEV_MODE=true` (set automatically by `bun dev`) auto-starts the game when the first player connects — no need to wait for a second player.
- `bun --watch` provides hot reload; file changes restart the server automatically.
- Both apps share port 3000, so stop one before starting the other.
