# MongoDB Client

A cross-platform desktop MongoDB client built with [Electron](https://www.electronjs.org/), [React](https://react.dev/), and TypeScript. Connect to MongoDB instances, browse collections, run find and aggregation queries, export results, and generate queries from natural language with the built-in Query Helper.

## Features

- **Connection management** — Save, edit, and delete connection profiles (name + URI). Configurations persist locally via `electron-store`.
- **Automatic driver selection** — On connect, the app tries MongoDB Node.js drivers v6 → v5 → v4 → v3 until one succeeds, then remembers the working driver for that connection.
- **Database browser** — List collections, paginate documents, and view results in table or JSON mode.
- **Flexible querying** — Run `find` queries or aggregation pipelines with optional filter, sort, projection, collation, hint, and read preference.
- **Query Helper** — Describe what you want in plain English; the backend infers schema from sample documents and returns a `MongoQueryParams` JSON object you can edit and run.
- **Export** — Export the current query result set to JSON Lines (`.jsonl`) via a save dialog.
- **Themes** — Light and dark UI (Bootstrap 5), with optional follow-system preference.
- **Cancellable operations** — Abort in-flight connection attempts or long-running queries (Stop in the query UI).

## MongoDB compatibility

Each driver wrapper checks the server wire version after connect and falls back to an older driver when needed:

| Wrapper package        | Node driver | Min wire version | MongoDB server (approx.) |
|------------------------|-------------|------------------|--------------------------|
| `mongodb-wrapper-v6`   | 6.x         | 8                | 4.2+                     |
| `mongodb-wrapper-v5`   | 5.x         | 7                | 4.0+                     |
| `mongodb-wrapper-v4`   | 4.x         | 6                | 3.6+                     |
| `mongodb-wrapper-v3`   | 3.x         | 3                | 3.0+ (legacy)            |

Connection URIs should include the target database name (for example `mongodb://localhost:27017/mydb`).

## Architecture

```mermaid
flowchart LR
  subgraph electron [Electron shell]
    Main[main.js]
    Preload[preload.js]
    Store[(electron-store)]
  end
  subgraph ui [Frontend - React / Vite]
    Pages[Pages & components]
    API[api/backend.ts]
  end
  subgraph logic [Backend - TypeScript]
    Index[index.ts]
    ConnSvc[ConnectionService]
    DbSvc[DatabaseService]
    Drivers[mongoDriverChooser]
  end
  subgraph pkgs [packages/]
    W3[mongodb-wrapper-v3]
    W4[mongodb-wrapper-v4]
    W5[mongodb-wrapper-v5]
    W6[mongodb-wrapper-v6]
  end
  Pages --> API
  API -->|IPC| Preload
  Preload --> Main
  Main --> Index
  Main --> Store
  Index --> ConnSvc
  Index --> DbSvc
  Index --> Drivers
  Drivers --> W3 & W4 & W5 & W6
  DbSvc --> Drivers
```

- **Electron main process** (`main.js`) — Window lifecycle, IPC routing, file save dialogs, preferences, and logging (Pino; pretty in dev, file in production).
- **Preload** (`preload.js`) — Exposes a safe `window.electronAPI` bridge to the renderer.
- **Frontend** (`frontend/`) — React 19 UI served by Vite in development (`http://localhost:5173`) or from `frontend/dist` in packaged builds.
- **Backend** (`backend/src/`) — MongoDB operations and business logic, compiled to `backend/dist` and loaded by the main process (not a separate HTTP server in the desktop app).
- **Driver wrappers** (`packages/mongodb-wrapper-v*`) — Thin adapters around specific `mongodb` npm versions with wire-version validation.

## Prerequisites

- [Node.js](https://nodejs.org/) 20+ (22 used in CI for backend tests)
- npm

## Getting started

### 1. Clone and install

```bash
git clone https://github.com/appler1009/mongodb-client.git
cd mongodb-client
npm install
```

`postinstall` runs `electron-builder install-app-deps` for native Electron dependencies.

### 2. Build driver wrappers

The backend depends on local wrapper packages. Build them once (or after wrapper changes):

```bash
for dir in packages/mongodb-wrapper-v*; do
  (cd "$dir" && npm install && npm run build)
done
```

### 3. Development

Starts the Vite dev server and Electron with a live-reloading UI:

```bash
npm run dev
```

This runs `build-backend` (install + compile `backend/`), then concurrently:

- `frontend` Vite dev server on port **5173**
- Electron loading `http://localhost:5173`

Individual steps if needed:

```bash
npm run build-backend    # compile backend TypeScript
npm run build-frontend   # production frontend build
cd frontend && npm run dev
npm run start-electron-dev
```

### 4. Production package

Builds backend and frontend, then packages the app with `electron-builder` (output in `release/`):

```bash
npm run package
```

Platform targets are defined in root `package.json` under `build` (NSIS on Windows, DMG on macOS, AppImage on Linux).

## Project layout

```
mongodb-client/
├── main.js                 # Electron main process & IPC
├── preload.js              # contextBridge API for the renderer
├── package.json            # Root app & electron-builder config
├── backend/
│   └── src/
│       ├── index.ts        # Backend entry & IPC-facing handlers
│       ├── services/       # ConnectionService, DatabaseService, driver chooser
│       └── __tests__/      # Jest unit tests
├── frontend/
│   └── src/
│       ├── pages/          # HomePage, ConnectionManager, DatabaseBrowser
│       ├── components/     # QueryForm, DocumentViewer, etc.
│       └── api/backend.ts  # Typed wrappers around electronAPI
├── packages/
│   ├── mongodb-wrapper-v3/
│   ├── mongodb-wrapper-v4/
│   ├── mongodb-wrapper-v5/
│   └── mongodb-wrapper-v6/
├── resources/              # App icons for packaging
└── .github/workflows/      # CI: backend tests, multi-OS dev builds
```

## Testing

Backend unit tests use Jest with coverage (uploaded to Codecov on CI):

```bash
# Build wrappers first (same as above), then:
cd backend
npm ci
npm test
```

CI workflow: `.github/workflows/backend-tests.yml` (runs on pushes to `main`, `dev`, `test-cases`, and PRs to `main`).

Pushes to `dev` also trigger `.github/workflows/build-dev.yml`, which builds installable artifacts on Ubuntu, Windows, and macOS.

## Query Helper

The Query Helper sends collection context (inferred schema and optional sample documents) to a hosted chat-completions endpoint and expects a `MongoQueryParams` JSON object in return. No API keys are required in local `.env` files for normal app use.

In the UI:

1. Select a collection.
2. Enter a natural-language prompt (for example, “users created in the last 7 days, newest first”).
3. Optionally enable **Share sample documents** to include redacted examples in the request.
4. Use **Cmd/Ctrl+Enter** to generate; repair and validate JSON with `jsonrepair` before running.

## Data storage

| Data              | Location                                      |
|-------------------|-----------------------------------------------|
| Saved connections | User data dir → `connections.json`            |
| UI preferences    | User data dir → config store (theme, window)  |
| Production logs   | OS logs directory → `{app name}.log`          |

## Scripts (root)

| Script                    | Description                                      |
|---------------------------|--------------------------------------------------|
| `npm run dev`             | Dev: build backend + Vite + Electron             |
| `npm run build-backend`   | Install and compile `backend/`                   |
| `npm run build-frontend`  | Install and production-build `frontend/`         |
| `npm run package`         | Full build + `electron-builder` release          |
| `npm run start-electron-dev` | Launch Electron only (expects Vite running) |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for branch strategy (`dev` vs `main`), CI workflows, and the release tagging process.

## License

[Apache License 2.0](LICENSE)

## Author

[appler1009](https://github.com/appler1009)
