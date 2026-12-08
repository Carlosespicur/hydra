---
name: add-ipc-call
description: Add a new IPC call between the renderer/big-picture and the Electron main process in Hydra (handler, preload bridge, type declaration, renderer usage, OTA safety). Use when asked to add, expose or wire a `window.electron` method, an `ipcMain` handler, or a main-to-renderer event.
---

# Add an IPC call (Hydra)

Every request/response IPC call touches four places. Missing any one fails at
typecheck or at runtime. Use `openAuthWindow` as the reference example.

## 1. Main handler: `src/main/events/<domain>/<kebab-name>.ts`

```ts
import { registerEvent } from "../register-event";

const myCall = async (_event: Electron.IpcMainInvokeEvent, arg: string) => {
  // ...
};

registerEvent("myCall", myCall);
```

- One handler per file, using `registerEvent`. Do not add an inline
  `ipcMain.handle` to `src/main/events/index.ts`, even for a one-liner: a few
  legacy handlers live there, but new ones follow the file-per-handler layout
  so each call stays findable and importable from its domain.
- `registerEvent` JSON-round-trips the result so non-serializable values
  (class instances, Dates) become plain data. Pass `{ jsonSafeResult: true }`
  as the third argument when the result is already plain JSON, such as a
  number or a flat object of strings.
- Pick the existing domain that fits (`misc` for small app-level calls). Create
  a new domain folder only when asked or when nothing fits.
- The first handler parameter is always the event, even if unused (`_event`).
- Validate untrusted args at the boundary when they are not primitives (see
  `events/friends/show-toast-in-main-window.ts`).
- Use `logger` from `@main/services`, never `console`.
- The event name string must be identical in the handler and the preload.

## 2. Register the file

Each domain folder has an `index.ts` of side-effect imports:

```ts
import "./my-call";
```

- Add the import to `src/main/events/<domain>/index.ts`.
- If the domain folder is new, also add `import "./<domain>";` to
  `src/main/events/index.ts`. An unimported file is never registered and the
  call fails at runtime with "No handler registered".

## 3. Preload bridge: `src/preload/index.ts`

Add the method inside the `window.electron` object, grouped under its domain
comment (`/* Auth */`, etc.):

```ts
myCall: (arg: string) => ipcRenderer.invoke("myCall", arg),
```

For main-to-renderer events, send from main with
`WindowManager.sendToAppWindows("on-x", payload)` (from `@main/services`). It
reaches the main window, big-picture and the social windows; a bare
`mainWindow.webContents.send` would miss the others. Send from the place that
already owns the change (for example `updateUserPreferences` for a preference),
not from a new handler. Then expose a subscription that returns an unsubscribe
function, as `onShowToast` does:

```ts
onX: (cb: (payload: X) => void) => {
  const listener = (_event: Electron.IpcRendererEvent, payload: X) => cb(payload);
  ipcRenderer.on("on-x", listener);
  return () => ipcRenderer.removeListener("on-x", listener);
},
```

## 4. Type declaration: `src/renderer/src/declaration.d.ts`

Add the matching signature to the `electron` interface, under the same domain
comment. It must mirror the preload signature exactly:

```ts
myCall: (arg: string) => Promise<void>;
```

Shared types the signature needs live in `@types` or `@shared`.

For a subscription, type the unsubscribe return as `() => Electron.IpcRenderer`
and the callback as `(payload: X) => void`. That is what the neighbouring
`on*` declarations use, so a new one stays consistent and typechecks the same.

## 5. Use it from the renderer

- Main UI: `window.electron.myCall(arg)`.
- big-picture: `globalThis.window.electron.myCall(arg)`. Some big-picture hooks
  read `electron` through a local typing (see `use-user-preferences.hook.ts`),
  so also add the member there when you use it from big-picture.
- If the user named where it will be used (a settings screen, a modal), wire
  the call there. If they did not, leave the call site out and say which
  guarded snippet to paste.

## 6. OTA safety (do not skip)

The renderer is served over the air to older installs whose preload does not
have the new member. Calling it unguarded throws there. If the call can ship
over the air, guard it:

```ts
window.electron.myCall?.(arg);
// or
if (typeof window.electron.myCall === "function") { ... }
```

`yarn check:ota-bridge` fails on unguarded usage of members added after the
last release tag.

## 7. Verify

```bash
yarn typecheck
yarn check:ota-bridge
yarn lint
yarn test        # if the handler has logic worth a test next to it
```

Report which of the four places you touched and the result of each command. If
the checkout has no `node_modules` (a fresh worktree), say that nothing was
typechecked rather than implying it passed.

## Common mistakes

- Handler file created but not imported in the domain `index.ts`.
- Event name typo between `registerEvent`, `ipcRenderer.invoke` and
  `ipcMain`/`send`.
- Preload and `declaration.d.ts` signatures out of sync.
- Returning a non-plain object and expecting its methods on the renderer side.
- Unguarded new bridge member in code that ships over the air.
