# web-geometry-pose

Browser-oriented, geometry-first pose estimation. TypeScript monorepo (npm workspaces) plus a static demo page.

- `packages/core` (`@lumetriq/geometry-core`): shared types, template projection/matching engine (`estimatePose`).
- `packages/client` (`@lumetriq/geometry-client`): browser SDK wrapping the core engine.
- Root `index.html` + `app.js`: static demo that uses the built core `dist` and loads `three` from a CDN.

## Cursor Cloud specific instructions

- Standard commands live in the root `package.json` and `README.md`:
  - Build both packages: `npm run build` (compiles `core` then `client`; the demo depends on `packages/core/dist`).
  - Type-check: `npm run typecheck`. There is no ESLint/lint config; typecheck is the static-analysis gate.
  - There are no automated tests in this repo.
- Run the demo (static server): `python3 -m http.server 8080` from the repo root, then open `http://localhost:8080/`. There is no dev server / bundler.
- `app.js` imports the core engine from `./packages/core/dist/engine.js`, so you must run `npm run build` (or at least `npm run build:pages`) before serving, otherwise the demo fails to load the engine.
- The demo loads `three` from `https://unpkg.com` at runtime, so serving the page needs outbound internet access.
- Camera caveat: clicking "Start Demo" calls `getUserMedia`. The cloud VM has no physical camera, so the HUD shows `camera: failed [Requested device not found]`. This is expected and NOT a code bug; the three.js scene (rotating cube) still renders. To exercise the core `estimatePose` logic headlessly, import `packages/core/dist/engine.js` from a Node ESM script and pass synthetic `lines`.
