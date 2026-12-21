# chunk-reload

After a deploy, a browser tab whose JavaScript chunk 404s reloads once and picks up the new build.

People already search for this: `ChunkLoadError: Loading chunk`.

## Install

```ts
import "chunk-reload/install"
```

### Vite production builds

With Vite 7, the optional plugin can add the deploy ID and install the listener
from your Vite config instead of requiring edits to the client entry or HTML:

```ts
import { defineConfig } from "vite"
import { chunkReloadPlugin } from "chunk-reload/vite"

export default defineConfig({
  plugins: [chunkReloadPlugin()],
})
```

The plugin only runs for client production builds that process HTML. It does
not run in dev, library builds without HTML, or SSR builds. For SSR apps that
render their own HTML, keep the manual client import and deploy ID setup below.

- `deployId`: use a non-blank ID such as a commit SHA or release ID. If omitted,
  a stable fingerprint is derived from the emitted JS and assets. Supply a
  release ID if HTML-only changes should get a distinct ID.
- `install: false`: only inject the meta tag; keep your manual client installer.
- `enabled: false`: inject neither the meta tag nor the installer.

Remove the manual meta tag when switching to the plugin (and remove the manual
installer unless using `install: false`). The Vite integration adds no runtime
dependency to the core package.

### Bundler setup

Import it once at the top of your client entry point:

- **Vite (`src/main.ts` or `src/main.tsx`):**
  ```ts
  import "chunk-reload/install"
  ```
- **webpack (`src/index.ts` or `src/index.js`):**
  ```ts
  import "chunk-reload/install"
  ```
- **Next.js App Router (`app/providers.tsx`, or a client component rendered in `app/layout.tsx`):**
  ```ts
  "use client"
  import "chunk-reload/install"
  ```
- **React component cleanup (`useEffect`, including StrictMode):**
  ```tsx
  import { useEffect } from "react"
  import { installChunkReload } from "chunk-reload"

  export function ChunkReloadListener() {
    useEffect(() => installChunkReload(), [])
    return null
  }
  ```

Common error messages this handles:
- `TypeError: Failed to fetch dynamically imported module`
- `TypeError: error loading dynamically imported module`
- `ChunkLoadError: Loading chunk`
- `Loading CSS chunk`
- `Failed to load chunk`
- `Importing a module script failed`
- `Unable to preload CSS for`

For app-specific errors, call the installer directly in place of the import above:

```ts
import { installChunkReload } from "chunk-reload"

installChunkReload({
  match: (error) => error instanceof Error && error.message === "App loader: bundle missing",
})
```

`match` runs only when built-in detection misses an error. Returning `true` uses the same one-reload guard. If `match` throws, the error is ignored.

## Where it runs

The code lives in the frontend bundle only. It is not a backend. You can set an optional static meta tag `name="deploy-id"`, or set `window.__CHUNK_RELOAD_DEPLOY_ID`. When both are present and non-blank, the `<meta name="deploy-id">` tag takes precedence. There is no database.

```html
<meta name="deploy-id" content="2026-12-16.1" />
```

```ts
// Fallback when no non-blank meta tag is set:
window.__CHUNK_RELOAD_DEPLOY_ID = "2026-12-16.2"
```

Before reloading, the listener writes a JSON object with shape `{"previous": string | null, "next": string | null}` to `sessionStorage` under `chunk-reload:deploy`:

```ts
const deploy = JSON.parse(sessionStorage.getItem("chunk-reload:deploy") ?? "null")
// e.g. { previous: "2026-12-16.1", next: "2026-12-16.2" }
```

## Start

The listener is an afternoon. To run the demo:

```bash
cd demo
npm install
npm run dev
```

Click "Simulate missing chunk". The page reloads once.

## v0

v0 listens for a failed chunk and reloads one time. It does not add telemetry; the Vite plugin is opt-in.

One reload only covers a tab one deploy behind.

## Behavior

- sessionStorage key: `chunk-reload:once` (set to `1` before the reload)
- Listens for `error`, `unhandledrejection`, and `vite:preloadError`
- Reloads for these chunk-load failures:
  - **webpack:** error name `ChunkLoadError` or a message containing `Loading chunk`.
  - **webpack CSS chunks:** a message containing `Loading CSS chunk` (mini-css-extract-plugin)
    or `Loading css chunk` (built-in CSS loading).
  - **Turbopack / Next.js:** a message containing `Failed to load chunk`.
  - **Vite and other native dynamic imports:** a browser message containing
    `Failed to fetch dynamically imported module`, `error loading dynamically imported module`,
    or `Importing a module script failed`.
  - **Vite CSS preload errors:** a message containing `Unable to preload CSS for`.
- Before reload, stores previous and next deploy ids as JSON in sessionStorage under `chunk-reload:deploy`
- If `chunk-reload:once` is already set, it does not reload again
- If `window` is missing (SSR), `installChunkReload` returns a no-op function without attaching listeners
- `installChunkReload()` returns an uninstall function that removes the three listeners so it can be cleanly detached or reinstalled
- The matched message substrings are re-exported from the package root as read-only `CHUNK_LOAD_MESSAGES`

## First session

1. At the repo root, run `npm install`.
2. Run `npm run build`.
3. Change into the demo with `cd demo`.
4. Run `npm install`.
5. Run `npm run dev`.
6. Open the local page Vite prints.
7. Click "Simulate missing chunk" once.
8. Confirm the page reloads and the line shows `Reload flag:` plus a value.
9. Click the button again and confirm the page does not reload.
10. Read `src/install.ts`.

## Contributing

Issues and pull requests are welcome at https://github.com/jeeem/chunk-reload.

Run `npm test`. Keep the one-reload behavior. A pull request should say what changed and how it was tested.

Coding agents should follow the same rules in [CONTRIBUTING.md](CONTRIBUTING.md) and [AGENTS.md](AGENTS.md).

If you find this package useful, please star the repo on GitHub.

See the [chunk-load error reference](docs/error-reference.md) for example messages, event paths and default matches.

See the [CDN and web server caching guide](docs/cdn-caching.md) for recommended `Cache-Control` headers and SPA fallback snippets.
