# AGENTS.md

Template repo for Tauri desktop apps. The root holds only scaffolding (Taskfile, CI, lint, env); the actual Tauri app lives in `apps/`, which is gitignored and generated on demand.

## Toolchain

- Node 24 (`.nvmrc`). Local default may be older; run `nvm use` (or `nvm use 24`) before npm/task.
- Task runner: `go-task` (`task`). All build/lint/env tasks go through it.
- `taskfiles/` is a git submodule (`koromerzhin/taskfiles`). Clone with `--recursive`; run `git submodule update --init --recursive` if missing.

## Setup

```sh
nvm use 24
npm install                      # root deps (release-it)
task env:init                    # create .env from .env.example
task create:apps                 # npm create tauri-app@latest apps -- --yes
cd apps && npm install
```

## Commands

- `task --list` — available tasks.
- `task lint:all` — runs `lint:yml`, `lint:md`, `lint:action` (ignores `taskfiles/` and `apps/`).
- `task env:init` / `task env:validate` — `.env` management (required vars: `PROJECT_NAME`, `ENVIRONMENT` = development|staging|production).
- `task create:apps` — generate `apps/` (network; overwrites if present).
- `task hooks:install` / `task hooks:uninstall` — enable/disable `.githooks` (pre-commit runs `task lint:all`; commit-msg enforces Conventional Commits).
- `npm run release` — release-it; requires branch `main` and runs `git pull` + `task lint:all` first.
- App build: `cd apps && npm run tauri build` (CI matrix: linux/win/mac).
- `apps/` is a standard `create-tauri-app` project; use its package scripts (`tauri dev`, `tauri build`).

## Structure

- `Taskfile.yml` — root taskfile; includes `docker`, `utils`, `env`, `nodejs`, `download`, `lint` namespaces from the submodule.
- `.github/workflows/ci.yml` — lint → (create apps + install) → build; runs on `main`/`develop`.
- `.env` is gitignored; `.env.example` at root is empty (taskfiles submodule ships its own).
- `/apps` and `/node_modules` are gitignored.

## Gotchas

- No test suite exists; CI only lints and builds. Don't look for tests.
- `task lint:all` skips `taskfiles/` and `apps/`. To lint a single file: `npx yaml-lint <file>` / `npx markdownlint-cli <file>` (CHANGELOG.md excluded by md linter).
- release-it `requireBranch: main`, but default branch is `develop` — switch to `main` to release.
- `apps/` is generated and ignored; never commit it; CI regenerates it.
- `task create:apps` shells out to `npm create tauri-app@latest` (needs network).
- Node version mismatch will break installs; always `nvm use 24` first.
