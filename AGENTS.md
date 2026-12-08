# AGENTS.md

Guidance for AI coding agents working in this repository.

## Overview

Hydra Launcher: an Electron + React + TypeScript game launcher with a Rust native addon (`native/hydra-native`) and a libtorrent bridge (`native/torrent-bridge`). Package manager is **yarn** (npm is blocked via `engines`). CI uses Node 22.21.0.

## Commands

```bash
yarn dev                 # electron-vite dev (main + preload + renderer)
yarn dev:big-picture     # standalone Vite dev server for src/big-picture
yarn typecheck           # node + web projects (typecheck:node / typecheck:web)
yarn lint                # eslint --fix
yarn format-check        # prettier --check (husky pre-commit runs `yarn format`)
yarn test                # node:test over src/**/*.test.{ts,cjs} and scripts/*.test.mjs
yarn build:native        # rebuild the Rust addon (also run by postinstall)
yarn check:ota-bridge    # see "OTA renderer" below
```

Run a single test file (no jest/vitest; tests use `node:test` via a ts-node loader):

```bash
node --import ./scripts/register-ts-node.mjs --test src/shared/achievement-list.test.ts
```

CI (`.github/workflows/lint.yml`) runs commitlint on the last commit, then test, typecheck, lint, format-check. Commits must be Conventional Commits.

## Architecture

Three Electron processes plus shared code, wired by path aliases (`tsconfig.node.json` / `tsconfig.web.json`): `@main/*`, `@renderer/*`, `@shared`, `@types`, `@locales`.

- **`src/main`**: main process. `main.ts` does startup (loads preferences, resumes downloads, starts services); `services/` holds long-lived logic (download managers, Epic/Steam, cloud save, achievements, emulators, Wine/Proton, etc.), re-exported from `@main/services`.
- **`src/main/events/<domain>/`**: IPC handlers. Each file calls `registerEvent("name", handler)` (`events/register-event.ts`), which wraps `ipcMain.handle` and JSON-roundtrips results (pass `jsonSafeResult: true` to skip). Every domain folder must be imported in `events/index.ts` to be registered.
- **`src/preload/index.ts`**: the single `window.electron` bridge. Adding an IPC call means: handler in `events/`, method in preload, typed in `src/renderer/src/declaration.d.ts`, then use from the renderer.
- **`src/main/level`**: persistence is LevelDB (`classic-level`), organized as typed sublevels in `level/sublevels/` with key builders in `levelKeys`. There is no SQL database.
- **`src/renderer/src`**: main UI (pages, components, Redux Toolkit slices in `features/`, hooks, services).
- **`src/big-picture`**: separate controller-first UI with its own Vite config. It ships inside the renderer bundle (see `src/renderer/src/main.tsx`) and reuses `@renderer`, `@shared`, `@locales` aliases.
- **`src/shared`**: pure code used by main, renderer and big-picture (most unit tests live here and next to main services).
- **`src/locales/<lang>/translation.json`**: i18next resources, 30+ languages; `en` is the source.
- **`native/`**: Rust addon (`hydra-native`), `torrent-bridge` (libtorrent wrapper; prebuilt binaries for Windows/Linux x64 are committed by a workflow, set `HYDRA_TORRENT_BRIDGE_FROM_SOURCE=1` to force a source build), Epic helpers. `scripts/` has build/packaging helpers (legendary, Epic runtime) with their own `*.test.mjs`.

### OTA renderer

App vX.Y.Z loads its renderer over the air from the `release/vX.Y.Z` deploy but keeps the preload/main from tag vX.Y.Z. A renderer that calls a `window.electron` member added to the preload after that tag throws on older installs. `yarn check:ota-bridge` (`scripts/check-ota-bridge.mjs`) fails on such usages; guard new bridge calls with `x?.()` or `typeof x === "function"` when they may ship over the air.

### Build

`electron.vite.config.ts` minifies and obfuscates production main/preload chunks (javascript-obfuscator); behavior differences between `dev` and a production build are possible.

## Conventions

### Logging

- **Always use `logger` instead of `console`** in both main and renderer processes.
- Main process: `import { logger } from "@main/services";`
- Renderer process: `import { logger } from "@renderer/logger";`
- Replace all instances of:
  - `console.log()` → `logger.log()`
  - `console.error()` → `logger.error()`
  - `console.warn()` → `logger.warn()`
  - `console.info()` → `logger.info()`
  - `console.debug()` → `logger.debug()`
- Do not use `console` for any logging purposes.

### Internationalization (i18n)

- All user-facing strings must be translated using i18next.
- Use the `useTranslation` hook in React components: `const { t } = useTranslation("namespace");`
- Add new translation keys to `src/locales/en/translation.json`.
- Never hardcode English strings in the UI code.
- Placeholder text in form fields must also be translated.

### Code Style

- Use ESLint and Prettier for code formatting.
- Follow TypeScript strict mode conventions.
- Use async/await instead of promises when possible.
- Prefer named exports over default exports for utilities and services.

### ESLint Issues

- **Always try to fix ESLint errors properly before disabling rules.**
- When encountering ESLint errors, explore these solutions in order:
  1. **Fix the code to comply with the rule** (e.g., add missing required elements, fix accessibility issues).
  2. **Use minimal markup to satisfy the rule** (e.g., add empty `<track>` elements for videos without captions, add `role` attributes).
  3. **Only disable the rule as a last resort** when no reasonable solution exists.
- When disabling a rule, always include a comment explaining why it's necessary.
- Examples of proper fixes:
  - For `jsx-a11y/media-has-caption`: add `<track kind="captions" />` even if no captions are available.
  - For `jsx-a11y/alt-text`: add meaningful alt text or `alt=""` for decorative images.
  - For accessibility rules: add appropriate ARIA attributes rather than disabling.

### TypeScript Array Syntax

- **Always use `T[]` syntax instead of `Array<T>`** for array types.
- Prefer: `string[]`, `number[]`, `MyType[]`.
- Avoid: `Array<string>`, `Array<number>`, `Array<MyType>`.
- This applies to all type annotations, type assertions, and generic type parameters.

### Comments

- Keep comments concise and purposeful; avoid verbose explanations.
- Focus on the "why" or non-obvious context, not restating the code.
- Prefer self-explanatory naming and structure over excessive comments.
- Do not comment every line or obvious behavior; remove stale comments.
- Use docblocks only where they add value (public APIs, complex logic).
