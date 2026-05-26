# Migration plan: Electron → Tauri 2 + Bun

**Branch:** `plan/tauri-bun-migration`  
**Status:** Planning (no implementation)  
**Last updated:** 2026-05-26

## Goals

| Goal | Rationale |
|------|-----------|
| Replace Electron with **Tauri 2** | Smaller install size, lower memory, native webview, Rust shell for OS integration |
| Run backend on **Bun** | Native TypeScript execution, faster cold start than Node+tsc, align tooling on one runtime |
| Preserve product behavior | Connection profiles, multi-driver MongoDB, query UI, export, Query Helper, themes |
| Minimize big-bang risk | Strangler pattern: abstract APIs first, run Electron and Tauri in parallel during transition |

## Non-goals (initial release)

- Rewriting `DatabaseService` / driver logic in Rust
- Changing the React UI stack (keep Vite + React 19 + Bootstrap)
- Replacing the four `mongodb-wrapper-v*` packages (still required for wire-version fallback)
- Mobile or web-only deployment

---

## Current architecture (inventory)

```
┌─────────────────────────────────────────────────────────────┐
│ Electron main (main.js) ~620 LOC                            │
│  • BrowserWindow, menus, dialogs, window state              │
│  • electron-store (preferences + connections)               │
│  • pino logging (pretty dev / file prod)                    │
│  • 18 ipcMain.handle channels → backend/dist/index.js       │
└───────────────────────────┬─────────────────────────────────┘
                            │ require() + IPC
┌───────────────────────────▼─────────────────────────────────┐
│ preload.js → window.electronAPI                             │
└───────────────────────────┬─────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────┐
│ frontend/ (React, Vite)                                     │
│  • api/backend.ts wraps electronAPI                         │
│  • Some direct window.electronAPI in ThemeContext, etc.     │
└─────────────────────────────────────────────────────────────┘

backend/src/ (~600 LOC business logic + tests)
  • index.ts — handlers, global Mongo client state, AI fetch
  • ConnectionService — electron-store CRUD
  • DatabaseService — queries, schema inference, export stream
  • mongoDriverChooser — v6→v3 fallback
  • Jest tests (19 suites, ~92% coverage)

packages/mongodb-wrapper-v{3,4,5,6}/ — thin driver adapters

Packaging: electron-builder (root package.json `build` config)
CI: backend-tests.yml, build-dev.yml (dev), build.yml (tag v* on main)
```

### Electron-specific touchpoints (must migrate)

| Area | Files / symbols | Notes |
|------|-----------------|-------|
| IPC bridge | `preload.js`, `main.js` ipcMain.* | 18 invoke channels |
| Persistence | `electron-store` in `main.js`, `ConnectionService` | Two stores: preferences + `connections.json` |
| Native UI | `dialog.showSaveDialog`, `Menu`, `shell.openExternal` | Tauri dialog / menu / opener plugins |
| Window lifecycle | `BrowserWindow`, `screen`, debounced bounds | `tauri-plugin-window-state` or custom |
| Backend bootstrap | `require('./backend/dist/index').initialize(connectionsStore)` | Store injected at init |
| Frontend API | `window.electronAPI`, `frontend/src/api/backend.ts` | Rename + swap transport |
| Build | `electron`, `electron-builder`, root `main.js` | Remove after cutover |
| Unused legacy | `forge.config.js`, `backend` express dep / `server.js` main | Clean up during migration |

---

## Target architecture

```
┌──────────────────────────────────────────────────────────────┐
│ Tauri 2 (Rust) — src-tauri/                                  │
│  • WebviewWindow, app menus, native dialogs                    │
│  • tauri-plugin-store (or file-based config in app_data_dir)  │
│  • Spawn / supervise Bun sidecar lifecycle                     │
│  • Optional: thin #[tauri::command] only for dialog/paths      │
└────────────────────────────┬─────────────────────────────────┘
                             │ loopback HTTP (recommended)
                             │ or Tauri events / stdin JSON-RPC
┌────────────────────────────▼─────────────────────────────────┐
│ Bun sidecar — backend/                                       │
│  • bun run src/server.ts (native TS, no tsc step in dev)       │
│  • Hono or Express HTTP router → existing service layer        │
│  • Same ConnectionService / DatabaseService / driver chooser │
└────────────────────────────┬─────────────────────────────────┘
                             │
┌────────────────────────────▼─────────────────────────────────┐
│ frontend/ (React + Vite)                                       │
│  • @tauri-apps/api for shell-only ops (save dialog, open URL) │
│  • fetch('http://127.0.0.1:{port}/...') for MongoDB ops        │
│  • Vite `tauri` integration (Tauri CLI dev)                    │
└────────────────────────────────────────────────────────────────┘
```

### Recommended integration pattern: **Bun HTTP sidecar**

**Why not pure `#[tauri::command]` for MongoDB?**

- MongoDB logic already lives in TypeScript with four npm driver versions.
- Reimplementing in Rust (`mongodb` crate) is a separate product, not a migration.
- Calling Bun synchronously from Rust per IPC invoke adds serialization overhead and complicates `AbortController` / streaming export.

**Why HTTP on loopback?**

- Maps 1:1 from today’s `ipcMain.handle` handlers to REST-ish routes.
- Frontend can use `fetch` + `AbortSignal` for query cancellation (same semantics as today).
- Bun runs as a **Tauri sidecar** (`externalBin` in `tauri.conf.json`) compiled via `bun build --compile` for production.
- Rust starts sidecar on `RunEvent::Ready`, passes port + config path via env vars, kills on exit.

**Alternative (fallback):** stdin/stdout JSON-RPC between Rust and Bun if firewall/policy blocks even localhost (unlikely for desktop).

---

## Storage migration

Replace `electron-store` with a small **`ConfigStore` interface** (get/set JSON) implemented twice during transition:

| Store | Electron (today) | Tauri target |
|-------|------------------|--------------|
| Connections | `connections.json` via electron-store | `app_data_dir/connections.json` via `tauri-plugin-store` or direct `std::fs` from Rust passing path to Bun |
| Preferences (theme, window) | electron-store defaults | `tauri-plugin-store` or Bun reading path from env `APP_CONFIG_DIR` |

**Action:** Refactor `ConnectionService` to depend on `ConfigStore`, not `electron-store`. Enables testing with in-memory store and removes Electron from backend tests.

---

## API surface mapping

### MongoDB & connections (→ Bun HTTP)

| Current IPC channel | Proposed HTTP route | Method |
|---------------------|---------------------|--------|
| `connections:getConnections` | `/connections` | GET |
| `connections:addConnection` | `/connections` | POST |
| `connections:updateConnection` | `/connections/:id` | PUT |
| `connections:deleteConnection` | `/connections/:id` | DELETE |
| `mongo:connect` | `/mongo/connect` | POST `{ connectionId, attemptId }` |
| `mongo:disconnect` | `/mongo/disconnect` | POST |
| `mongo:cancelConnection` | `/mongo/connect/:attemptId` | DELETE |
| `database:getCollections` | `/database/collections` | GET |
| `database:getDocuments` | `/database/collections/:name/documents` | GET + query params |
| `database:cancelQuery` | `/database/queries/:queryId` | DELETE |
| `database:exportDocuments` | `/database/collections/:name/export` | POST → temp file path |
| `database:getDocumentCount` | `/database/collections/:name/count` | GET |
| `ai:getCollectionSchemaAndSampleDocuments` | `/ai/schema/:collection` | GET |
| `ai:generateQuery` | `/ai/generate` | POST |

### Shell-only (→ Tauri JS/Rust commands)

| Current IPC | Tauri replacement |
|-------------|-------------------|
| `file:save` | `@tauri-apps/plugin-dialog` `save()` + `fs` copy from temp export path |
| `theme:*` | `tauri-plugin-store` or Bun `/preferences/theme` (either is fine; store plugin keeps UI snappy offline) |
| `shell.openExternal` (menu) | `@tauri-apps/plugin-opener` |
| Window state | `tauri-plugin-window-state` |

---

## Phased migration

### Phase 0 — Spikes (1–2 weeks)

Validate assumptions before structural work.

| Spike | Pass criteria |
|-------|----------------|
| Bun + `mongodb@6` connect/query/disconnect | Same integration test as Jest against local MongoDB |
| Bun + all four wrappers (`mongodb-wrapper-v3`…`v6`) | Fallback connect works on 3.6+ and 4.2+ test instances |
| `bun build --compile` sidecar | Binary runs on macOS arm64; size acceptable (<~80MB acceptable for v1) |
| Bun + `pino` / `fetch` (Query Helper) | AI route returns valid JSON |
| Tauri 2 + Vite React dev | Hot reload works; webview loads `localhost:5173` |
| Tauri sidecar lifecycle | Start Bun on app ready, health check `GET /health`, clean shutdown |
| Export large collection | Stream to temp file; Tauri save dialog moves file; no memory blow-up |

**Deliverable:** `docs/spikes/tauri-bun-results.md` with pass/fail per platform (macOS, Windows, Linux).

---

### Phase 1 — Decouple backend from Electron (1 week)

**No Tauri yet.** Make backend host-agnostic.

1. Introduce `ConfigStore` interface; adapt `ConnectionService` + `initialize(store)`.
2. Add `backend/src/http/` — Hono (preferred, lightweight) or Express router calling existing exported functions from `index.ts`.
3. Refactor `index.ts`: split **pure handlers** from Electron `Store` typing; export `createApp(config: { store, logger })`.
4. Entry points:
   - `src/server.ts` — Bun HTTP server (`Bun.serve`), reads `PORT`, `CONFIG_DIR` from env.
   - Keep compilable for Node during transition: `npm run build` optional if Bun runs TS directly.
5. Add `GET /health` for sidecar readiness.
6. Port tests: run handlers via HTTP supertest or Bun test against in-memory store (can keep Jest initially via `bun test` compatibility or dual-run).

**Exit criteria:** Backend serves all MongoDB/connection/AI routes; zero `electron-store` imports in backend.

---

### Phase 2 — Frontend transport abstraction (3–5 days)

1. Add `frontend/src/api/client.ts` — interface `BackendClient` mirroring today’s `api/backend.ts`.
2. Implement `ElectronBackendClient` (current `window.electronAPI`) and `HttpBackendClient` (`fetch` to `import.meta.env.VITE_BACKEND_URL`).
3. Single export `backend` chosen by `import.meta.env.VITE_RUNTIME` (`electron` | `http`).
4. Replace direct `window.electronAPI` usage in `ThemeContext`, `CollectionBrowser`, `ConnectionManager` with the abstraction.

**Exit criteria:** Feature flag can point UI at HTTP backend while still shipping Electron build.

---

### Phase 3 — Tauri shell (2–3 weeks)

1. `npm create tauri-app` / `bunx @tauri-apps/cli init` inside repo (suggested layout below).
2. Configure `frontend` as `devUrl` + `frontendDist` in `tauri.conf.json`.
3. Register Bun binary as **sidecar** `binaries/mongodb-client-backend-{target}`.
4. Rust `setup` hook:
   - Resolve `app_data_dir`, create config files if missing.
   - Spawn sidecar with env: `PORT=0` (OS assigns) or fixed high port + lockfile, `CONFIG_DIR=...`.
   - Poll `/health` before showing main window.
5. Migrate native features:
   - Save export dialog → Tauri plugin from frontend (not Bun).
   - App menu → `tauri::menu` or JS menu API.
   - Logging → Rust tracing + sidecar stdout pipe, or Bun file log under `app_log_dir`.
6. Window state plugin; remove Electron window debounce logic.

**Exit criteria:** `bun tauri dev` runs full app on macOS; Windows/Linux smoke-tested.

---

### Phase 4 — Build, CI, and cutover (1–2 weeks)

1. **Remove:** `main.js`, `preload.js`, `electron`, `electron-builder`, root Electron `build` config.
2. **Root tooling:** `package.json` scripts → `tauri build`, `bun run --cwd backend dev`.
3. **CI updates:**

   | Workflow | Change |
   |----------|--------|
   | `backend-tests.yml` | `bun install` + `bun test` in `backend/`; build wrappers unchanged |
   | `build-dev.yml` | `tauri build` matrix (ubuntu, windows, macos); upload artifacts |
   | `build.yml` (release) | `tauri-apps/tauri-action` + platform signing; macOS notarize via Apple credentials (different from electron-builder but documented) |

4. **Signing:** Map existing secrets (`APPLE_ID`, cert) to Tauri/macOS docs; Windows Authenticode via `certificateThumbprint` in tauri.conf.
5. **Versioning:** Keep `v*` tags on `main`; release assets become `.dmg`, `.msi`/`.exe`, `.AppImage`/`.deb` per Tauri targets.
6. **Data migration:** On first Tauri launch, detect legacy Electron `userData` path and copy `connections.json` if present (one-time migration command in Rust or Bun).

**Exit criteria:** Tagged release on `main` produces installable artifacts without Electron; `dev` branch CI green.

---

## Proposed repository layout (after migration)

```
mongodb-client/
├── src-tauri/
│   ├── Cargo.toml
│   ├── tauri.conf.json
│   ├── capabilities/
│   └── src/
│       ├── main.rs          # sidecar spawn, menu, logging
│       └── lib.rs
├── backend/
│   ├── package.json         # "type": "module", scripts: dev, test, build:sidecar
│   ├── src/
│   │   ├── server.ts        # Bun entry
│   │   ├── http/routes.ts
│   │   ├── index.ts         # handlers (refactored)
│   │   └── services/ ...
│   └── bunfig.toml
├── frontend/                # unchanged structure, Tauri vite plugin
├── packages/mongodb-wrapper-v*/
├── binaries/                # compiled sidecars (gitignored, CI-produced)
├── docs/
│   └── TAURI_BUN_MIGRATION.md
├── package.json             # workspace root, tauri CLI scripts
└── bun.lock                 # optional: Bun workspaces at root
```

Consider **Bun workspaces** at root to link `frontend`, `backend`, and wrappers with one lockfile.

---

## Bun-specific tooling choices

| Concern | Recommendation |
|---------|----------------|
| Dev server | `bun run backend/src/server.ts` + `vite` via `tauri dev` |
| Tests | Migrate Jest → **Bun test** gradually (Jest works under Bun with `--preload` if needed short-term) |
| Typecheck | `tsc --noEmit` in CI until Bun native typecheck is sufficient |
| Sidecar binary | `bun build --compile --target=bun-darwin-arm64 ./src/server.ts` per CI matrix leg |
| Lockfile | `bun.lock` committed; drop root `package-lock.json` when Electron removed |

---

## Risk register

| Risk | Impact | Mitigation |
|------|--------|------------|
| `mongodb` native addons incompatible with Bun | High | Phase 0 spike; fallback to Node sidecar temporarily (`node dist/server.js`) |
| Sidecar binary size (4 drivers bundled) | Medium | Tree-shake unused wrappers in connect path; lazy `import()` per driver version |
| localhost HTTP blocked by enterprise policy | Low | Document JSON-RPC fallback; optional Unix socket |
| Query cancel over HTTP | Medium | Use `AbortSignal` on `fetch`; server honors `AbortController` (already in backend) |
| macOS notarization differences | Medium | Budget time in Phase 4; follow Tauri v2 notarization guide |
| Long-running export memory | Medium | Keep streaming write to temp file (already pattern in export flow) |
| Parallel Electron + Tauri maintenance | Medium | Time-box Phase 1–2; delete Electron in Phase 4, no extended dual ship |

---

## Open decisions

1. **HTTP framework:** Hono (Bun-native feel) vs Express (already in `package.json` but unused)?
2. **Config in Rust vs Bun:** Should Tauri own all file paths and pass to sidecar only, or should Bun read `tauri::path::app_data_dir` via env?
3. **Monorepo tool:** Bun workspaces only vs keep npm at root during transition?
4. **Auto-update:** Add `tauri-plugin-updater` in v1 Tauri release or later?
5. **Node fallback:** Ship Node sidecar as contingency if Bun spike fails?

Record decisions in `docs/TAURI_BUN_DECISIONS.md` as they are made.

---

## Effort estimate (rough)

| Phase | Duration (calendar) |
|-------|---------------------|
| 0 Spikes | 1–2 weeks |
| 1 Backend decouple | ~1 week |
| 2 Frontend abstraction | ~3–5 days |
| 3 Tauri shell | 2–3 weeks |
| 4 CI + cutover | 1–2 weeks |
| **Total** | **~6–9 weeks** (one developer, part-time buffers for signing/CI) |

---

## Immediate next steps

1. Review and approve this plan on branch `plan/tauri-bun-migration`.
2. Run **Phase 0 spikes** (Bun + mongodb + compile) — assign owner, track in issue checklist.
3. Open tracking issues per phase (label: `migration/tauri-bun`).
4. Do **not** merge to `dev` until spikes pass; merge plan doc only when team agrees on approach.

---

## References

- [Tauri 2 — Sidecar](https://v2.tauri.app/develop/sidecar/)
- [Tauri 2 — Calling the frontend](https://v2.tauri.app/develop/_sections/frontend-listen/)
- [Bun — `Bun.serve`](https://bun.sh/docs/api/http)
- [Bun — single-file executable](https://bun.sh/docs/bundler/executables)
- Internal: `CONTRIBUTING.md` (branch `dev` / release tags on `main`)
