# Contributing

## Git workflow

This repository uses a **two-branch integration model**: feature work lands on `dev`, and `main` is the release line.

### Branches

| Branch | Role |
|--------|------|
| **`main`** | Production-ready code. GitHub releases and installable builds are produced from here. |
| **`dev`** | Integration branch for ongoing work. Merged features are tested here before promotion to `main`. |
| **Feature branches** | Short-lived branches (for example `cancel-query`, `frontend-tests`) branched from `dev`, then merged back into `dev`. |

`origin/HEAD` points at `main`.

### Typical development flow

1. **Branch from `dev`**
   ```bash
   git checkout dev
   git pull origin dev
   git checkout -b my-feature
   ```

2. **Implement and commit** on the feature branch. Commit messages are short and descriptive (for example `Initial work on query cancel feature`, `Fixed tests`).

3. **Open a pull request into `dev`** (or merge locally and push `dev`). CI runs backend unit tests on pushes to `dev` and on PRs targeting `main` (see below).

4. **Merge into `dev`** when tests pass. Pushes to `dev` also trigger **dev builds** (multi-OS `electron-builder` artifacts uploaded as workflow artifacts — not published as GitHub Releases).

5. **Promote to `main`** when ready for release (merge `dev` → `main`, or cherry-pick as needed).

6. **Release** (only from `main`):
   - Bump `version` in root `package.json` (historically a commit message like `1.0.40`).
   - Merge/push to `main`.
   - Create and push an annotated tag matching the version: `v1.0.40` (must match `package.json` and sit on a commit reachable from `main`).
   ```bash
   git checkout main
   git pull origin main
   # merge dev if needed, bump version, commit
   git tag v1.0.40
   git push origin main --tags
   ```

### CI behavior

| Workflow | Trigger | What it does |
|----------|---------|----------------|
| **Tests** (`.github/workflows/backend-tests.yml`) | Push to `main`, `dev`, `test-cases`; PRs to `main` | Builds wrapper packages, runs `backend` Jest tests, uploads coverage to Codecov. |
| **Build for Dev** (`.github/workflows/build-dev.yml`) | Push to `dev` | Multi-OS `npm run package`; uploads artifacts (no release). |
| **Build Electron App and Release Notes** (`.github/workflows/build.yml`) | Push tag `v*` (e.g. `v1.0.40`) on `main` | Verifies tag is on `main`, builds all platforms, generates `RELEASE_NOTES.md` (via `scripts/generate-release-notes.js`), notarizes macOS DMG, creates a **GitHub Release** with binaries. |

Release tags must match `vMAJOR.MINOR.PATCH` and the tag commit must be an ancestor of `origin/main`.

### Versioning

- App version lives in root **`package.json`** (`version` field).
- Release tags use the **`v` prefix** (`v1.0.40` ↔ `"version": "1.0.40"`).
- `electron-builder` is configured with `"publish": null`; publishing is handled by the release workflow, not by electron-builder directly.

### Before you push

1. Build wrapper packages if you changed them:
   ```bash
   for dir in packages/mongodb-wrapper-v*; do
     (cd "$dir" && npm install && npm run build)
   done
   ```
2. Run backend tests:
   ```bash
   cd backend && npm ci && npm test
   ```
3. Smoke-test locally: `npm run dev` from the repo root.

### Secrets (maintainers)

Release and dev macOS builds expect repository secrets (signing, notarization, `XAI_API_KEY` for release notes). Contributors do not need these for day-to-day development or backend tests.
