# AGENTS.md

## Cursor Cloud specific instructions

### What this is
`web-geometry-pose` is a browser Geometry-first pose-estimation demo. There is no
backend server. Two pieces matter:

- **Core engine** (`@lumetriq/geometry-core`, `packages/core`): pure TypeScript pose
  estimator (`estimatePose`). Compiles to `packages/core/dist` (committed to git).
- **Static demo** (`index.html` + `app.js` at repo root): loads `three` from a CDN
  and imports the built core from `packages/core/dist/engine.js`.
- **Client SDK** (`@lumetriq/geometry-client`, `packages/client`): thin wrapper around
  the core; builds to `packages/client/dist` (git-ignored).

### Build / typecheck / run (see `package.json` scripts and `README.md`)
- Build both packages: `npm run build`. There is **no lint and no test** framework in
  this repo — do not look for `npm test`/`npm run lint`.
- Typecheck only: `npm run typecheck`.
- Serve the demo (static): `python3 -m http.server 8080` from the repo root, then open
  `http://localhost:8080/`.

### Non-obvious caveats
- The root demo imports `packages/core/dist/engine.js` directly. That `dist` is
  committed, so the demo works even without running a build. If you change
  `packages/core/src`, you **must** re-run `npm run build` (or the core build) for the
  demo to pick up the change — the browser loads the compiled `dist`, not `src`.
- `packages/client/dist` is git-ignored; run `npm run build` before relying on the
  client package.
- The demo needs a camera + device IMU. In a headless VM `getUserMedia` fails with
  `camera: failed (Requested device not found)` — this is expected, not a bug. To
  exercise the core estimator without a camera, call `estimatePose` from
  `packages/core/dist/index.js` in Node against a synthetic frame (lines + frameSize).
- `app.js` imports `three` from `https://unpkg.com/three@...`, so the demo page needs
  network access to load.
