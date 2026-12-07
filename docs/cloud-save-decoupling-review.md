# Cloud Save: revisión del acoplamiento a Hydra Cloud y plan de desacoplamiento

> Estado: revisión inicial (fork `Carlosespicur/hydra`, base `1582ab8`, v4.4.2).
> Objetivo: que el backend de cloud save sea configurable para poder usar una implementación propia (`hydra-cloud-server`, hoy vacío).

## 1. Qué hay hoy: tres "cloud saves" distintos

| Generación | Qué hace | Dónde vive | Formato remoto |
|---|---|---|---|
| **Legacy v1 ("artifacts")** | Ludusavi hace backup → `.tar` → PUT a URL prefirmada | `src/main/services/cloud-sync.ts`, `src/main/events/cloud-save/{upload-save-game,download-game-artifact,export-game-artifact,game-artifact-download}.ts`, renderer `context/cloud-sync`, big-picture `cloud-tab.tsx` | `/profile/games/artifacts*` |
| **v2 ("snapshots")** | Snapshot por fichero, direccionado por contenido (sha256), prepare → upload → commit, versión optimista, anclas de sync | `src/main/services/cloud-save/**` (~31k líneas con tests) + Rust `native/hydra-native/src/cloud_save/**` | `/profile/cloud-saves/*` |
| **Emulation saves** | Exporta tarjetas de memoria PS1/PS2 (`.mcs`/`.psu`) y las sube | `src/main/services/emulators/emulation-cloud-saves.ts`, `src/main/events/emulators/*` | `/profile/emulation-saves*` |

Qué ve cada juego (`renderer/src/pages/game-details/cloud-save-visibility.ts`):
- Steam / Epic / LaunchBox con emulador → **v2** (legacy solo como archivo de lectura).
- **LaunchBox sin emulador y resto → legacy v1 como sistema activo.** ⚠️ Si el backend custom solo implementa v2, estos juegos se quedan sin cloud save.

No es Hydra Cloud (no hay que tocarlo): `src/main/services/epic/cloud-save*.ts` es el cloud de Epic vía Legendary.

## 2. Puntos de acoplamiento

### A. Llamadas de red a la API de Hydra

**v2 — proceso main** (todas con `{ needsAuth: true, needsSubscription: true }`):

| Endpoint | Fichero |
|---|---|
| `GET /profile/cloud-saves/snapshots` | `services/cloud-save/list-remote-game-snapshots.ts:20` |
| `GET /profile/cloud-saves/snapshot-restore-manifest` | `services/cloud-save/resolve-remote-snapshot-targets.ts:44` |
| `GET /profile/cloud-saves/snapshot-download-urls` | `services/cloud-save/download-remote-snapshot-to-temp.ts:27` |
| `POST /profile/cloud-saves/prepare-snapshot` | `services/cloud-save/upload-local-game-snapshot.ts:65` |
| `POST /profile/cloud-saves/commit-snapshot` | `services/cloud-save/create-remote-snapshot-from-local-state.ts:90` |
| `DELETE /profile/cloud-saves/snapshots?…` | `services/cloud-save/delete-game-cloud-save-data.ts:101`, `untrack-cloud-save-custom-path.ts:48` (URL en `delete-game-cloud-save-data-policy.ts:18`) |
| `POST /games/shop-details` (catálogo, no storage) | `services/cloud-save/catalogue-title-ids.ts:116` |

**Legacy v1 — main:**
- `POST /profile/games/artifacts` + `axios.put(uploadUrl)` — `services/cloud-sync.ts:125-142`
- `POST /profile/games/artifacts/:id/download` — `events/cloud-save/game-artifact-download.ts:14`, luego `axios.get` en `download-game-artifact.ts:127` y `export-game-artifact.ts:65`

**Legacy v1 — renderer / big-picture, llamando directamente a la API vía el puente genérico `window.electron.hydraApi`:**
- `renderer/src/context/cloud-sync/cloud-sync.context.tsx:107` (listar), `:152` (freeze/unfreeze), `:203` (borrar)
- `renderer/src/pages/game-details/cloud-sync-rename-artifact-modal/…tsx:61` (renombrar)
- `big-picture/src/components/pages/game/game-settings-modal/cloud-tab.tsx:268, 468, 491`

**Emulation saves — main:** `services/emulators/emulation-cloud-saves.ts` (create/commit/list/download-url/delete/update), PUT/GET a URLs prefirmadas con `axios`.

### B. Autenticación y permiso de uso (suscripción)
- `HydraApi.validateOptions` aplica `needsAuth` / `needsSubscription` (`services/hydra-api.ts:638`).
- `services/cloud-save/cloud-save-access.ts` → `assertCloudSaveSubscription()` usa `HydraApi.isLoggedIn/hasActiveSubscription`; lo llaman ~15 eventos/servicios (`automatic-sync.ts:71,116,364`, `sync-game-cloud-save.ts`, `restore-remote-snapshot.ts`, `get-cloud-save-overview.ts`, eventos de custom path y destino de emulador…).
- `CloudSync.uploadSaveGame` lee la suscripción directamente del usuario guardado en LevelDB (`cloud-sync.ts:93-103`).
- Renderer: `getCloudSaveAccessAction(isAuthenticated, hasActiveSubscription)` (`shared/cloud-save-access.ts`) → `"sign-in" | "paywall" | "open"`; `useUserDetails().hasActiveSubscription` en `cloud-save-v2-context.tsx` (renderer y big-picture), `cloud-sync-panel.tsx`, `game-options-modal.tsx`, ajustes de emulación; modal de suscripción `HydraCloudFeature = "backup"`.

### C. Identidad: el estado local depende del usuario de Hydra
Las claves de LevelDB del estado de sync usan el `user.id` de Hydra (`levelKeys.user`):
- anclas de sync: `sync-anchor.ts:52` (`getCurrentUserId`), `sync-anchor-key.ts`
- rutas custom: `custom-path-store.ts:33` (duplicado de `getCurrentUserId`), `custom-path.ts:221`
- borrados pendientes: `pending-deletion-state.ts:11`
- limpieza: `clear-cloud-save-local-state.ts:25`

Sin usuario de Hydra logueado, v2 falla con *"Cloud save sync requires a signed-in user"*.

### D. Protocolo de almacenamiento ligado a S3
- La respuesta de `prepare-snapshot` debe traer exactamente `Content-Length` y `x-amz-checksum-sha256` en `requiredHeaders`, y se validan contra el fichero local (`upload-local-game-snapshot.ts:110-117`).
- Rust envía la subida con esas dos cabeceras fijas y trata 401/403 como `cloud_save_upload_url_expired` (`native/hydra-native/src/cloud_save/upload/upload_blob.rs:45-55`); la descarga es GET a URL prefirmada (`restore/download_blob.rs`).
- Consecuencia: **un backend propio con almacenamiento compatible con S3 (MinIO, R2, S3…) funciona sin cambiar Rust**. Otro tipo de almacenamiento (WebDAV, carpeta local/NAS) obliga a generalizar la capa de transferencia.

### E. El cliente valida el contrato de forma estricta
`cloud-save-contract.ts`, `upload-local-game-snapshot-helpers.ts` y `validateCommitResponse` rechazan claves de más o de menos, hashes que no sean `[a-f0-9]{64}`, `version` que no sea `baseVersion + 1`, etc. Para el servidor propio es una ventaja: **el contrato v2 ya está definido de forma ejecutable por el cliente**.

### F. Otras referencias a Hydra Cloud (no son almacenamiento)
- Regalos de suscripción: `/cloud-gifts/*`, `cloud-gift-notification-modal.tsx` (renderer y big-picture), `events/misc/notify-cloud-gift-resolved.ts`.
- Checkout de suscripción: `MAIN_VITE_CHECKOUT_URL`.
- Base de reglas de rutas de guardado: `DEFAULT_CLOUD_SAVE_MANIFEST_URL = https://cdn.losbroxas.org/manifest.yaml` (`native/hydra-native/src/cloud_save/manifest/source.rs`). La entrada nativa ya acepta un `source_url` opcional, pero TS nunca lo pasa. Es un candidato fácil para hacerlo configurable.
- Toda la API está detrás de una sola variable de build: `MAIN_VITE_API_URL`. No hay URL específica para cloud save.

## 3. Arquitectura propuesta

Un **puerto de backend** en el proceso main. La lógica de dominio (anclas, merge, planner, rutas custom, emuladores, Rust) no se toca; solo cambia el borde de red.

```ts
// src/main/services/cloud-save/backend/types.ts
export interface CloudSaveBackendCapabilities {
  snapshotsV2: boolean;
  legacyArtifacts: boolean;
  emulationSaves: boolean;
}

export type CloudSaveAccess =
  | { status: "open" }
  | { status: "sign-in" }
  | { status: "paywall" }          // solo Hydra
  | { status: "misconfigured"; reason: string };

export interface CloudSaveSnapshotBackend {
  listSnapshots(game: CloudSaveApiGame): Promise<unknown>;
  getRestoreManifest(snapshotId: string): Promise<unknown>;
  getDownloadUrls(snapshotId: string): Promise<unknown>;
  prepareSnapshot(payload: PrepareSnapshotRequest): Promise<unknown>;
  commitSnapshot(req: CommitSnapshotRequest): Promise<unknown>;
  deleteSnapshots(game: CloudSaveApiGame): Promise<void>;
}

export interface CloudSaveBackend {
  readonly id: "hydra" | "custom";
  readonly capabilities: CloudSaveBackendCapabilities;
  getAccess(): Promise<CloudSaveAccess>;
  /** Ámbito para las claves de estado local (anclas, rutas custom, borrados pendientes). */
  getAccountScope(): Promise<string>;
  snapshots: CloudSaveSnapshotBackend;
  legacyArtifacts?: LegacyArtifactBackend;   // opcional según capacidades
  emulationSaves?: EmulationSaveBackend;     // opcional según capacidades
}
```

- Los métodos devuelven `unknown` a propósito: los validadores actuales siguen siendo la única fuente de verdad del contrato.
- `HydraCloudSaveBackend` encapsula `HydraApi` y la regla de suscripción. `getAccountScope()` devuelve el `user.id` sin prefijo para que **las claves ya guardadas sigan valiendo** (sin migración).
- `CustomHttpCloudSaveBackend` usa su propia instancia de axios (`baseURL` + token propio) y habla **el mismo contrato v2** con `hydra-cloud-server`. `getAccountScope()` → `custom:<hash(baseURL)>:<accountId>`, para no mezclar anclas entre servidores.
- `getCloudSaveBackend()` elige según la configuración y avisa (evento) cuando cambia, de forma parecida a `HydraApi.onAuthContextChanged`, para invalidar operaciones en curso.

### Configuración
- Preferencia de usuario en LevelDB (`userPreferences.cloudSave = { provider, serverUrl }`) con un valor por defecto de build opcional (`MAIN_VITE_CLOUD_SAVE_PROVIDER`, `MAIN_VITE_CLOUD_SAVE_API_URL`).
- El token se guarda con `safeStorage` de Electron, nunca en claro en las preferencias.
- Nueva sección en Ajustes (renderer y big-picture): selector de proveedor, URL, token, botón "probar conexión" (`GET /health` o similar) y textos en `locales/*`.

## 4. Plan por fases

Cada fase se puede mergear por separado y deja la app funcionando igual con Hydra.

**Fase 1 — Separar la red sin cambiar comportamiento**
- Crear `backend/` con el puerto y `HydraCloudSaveBackend`.
- Sustituir las 7 llamadas v2 de §2.A por `getCloudSaveBackend().snapshots.*`.
- Añadir tests de contrato con un backend falso (ya existe la infraestructura `node --test`).
- Criterio: `yarn test` y `yarn typecheck` en verde, cero cambios de comportamiento.

**Fase 2 — Permiso de uso y estado en la UI**
- `assertCloudSaveSubscription` → `assertCloudSaveAccess()`, que delega en `backend.getAccess()`.
- `automatic-sync.ts` deja de leer `HydraApi` directamente.
- Nuevo IPC `getCloudSaveBackendState` → `{ id, access, capabilities }`; el renderer y big-picture lo usan en lugar de `getCloudSaveAccessAction(userDetails, hasActiveSubscription)`. El paywall solo se muestra cuando `status === "paywall"`.

**Fase 3 — Identidad del estado local**
- Unificar las 4 copias de `getCurrentUserId` en `backend.getAccountScope()`.
- Para Hydra no cambia ninguna clave; se añaden tests que lo comprueban.

**Fase 4 — Backend propio + configuración**
- `CustomHttpCloudSaveBackend`, preferencias, token con `safeStorage`, sección de ajustes, i18n.
- Permitir configurar `source_url` del manifest de reglas (opcional).

**Fase 5 — Legacy v1 y emulation saves**
- Mover las llamadas directas del renderer (§2.A) a IPC dedicados en main (de paso, deja de hacer falta el puente genérico para esto).
- Pasar `CloudSync` y `emulation-cloud-saves.ts` detrás de `legacyArtifacts` / `emulationSaves`.
- Ocultar la UI y saltarse el sync automático v1 de `process-watcher.ts:89-123` cuando el backend no tiene la capacidad.
- Decidir el caso de **LaunchBox sin emulador** (ver §5).

**Fase 6 — `hydra-cloud-server`**
- Implementar los 6 endpoints v2 + borrado con almacenamiento compatible con S3 (URLs prefirmadas que aceptan `x-amz-checksum-sha256`).
- Probar contra los validadores del cliente (se pueden reutilizar los fixtures de los tests de `cloud-save-contract.test.ts`).
- Cosas que el servidor debe cumplir: deduplicar blobs por `(hash, size)` (`status: "skip"`), control de versión optimista (`commit` → `version = baseVersion + 1`), como mucho un snapshot activo por juego, y caducidad de los pendientes.

**(Opcional) Fase 7 — Transferencia de blobs genérica**
- Solo si se quiere almacenamiento no compatible con S3. Cambiar `uploadLocalSaveBlob` (Rust + TS) para que reciba un mapa de cabeceras y validar en TS que `Content-Length` y el checksum coinciden con el fichero local, en vez de fijar los nombres de cabecera.

## 5. Decisiones abiertas

1. **Alcance del backend propio:** ¿solo v2, o también legacy v1 y emulation saves? Recomendación: solo v2 al principio, controlado por capacidades.
2. **LaunchBox sin emulador:** hoy usa legacy v1 como sistema activo. Con un backend solo v2 hay tres opciones: (a) implementar también v1 en el servidor, (b) llevar esos juegos a v2, o (c) aceptar que no tengan cloud save con el backend propio.
3. **¿Seguir necesitando sesión de Hydra con el backend propio?** El plan asume que no (identidad propia del servidor). Si se mantiene la sesión de Hydra, la fase 3 se simplifica.
4. **¿Configuración en tiempo de ejecución o en build?** Recomendación: en tiempo de ejecución (ajustes), con valor por defecto en build.
5. **Almacenamiento del servidor:** si es compatible con S3, la fase 7 no hace falta.
