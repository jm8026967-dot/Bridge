# Quest2PS5 Bridge — Cloudflare Pages source

This is the source project, not a prebuilt `dist` upload. Deploy it with Cloudflare Pages' Git integration so Cloudflare runs the build.

## Cloudflare Pages build settings
- Framework preset: None
- Root directory: `/` (repository root)
- Build command: `pnpm --filter @workspace/quest2ps5-bridge build`
- Build output directory: `artifacts/quest2ps5-bridge/dist/public`
- Install command: `pnpm install --frozen-lockfile`
- Environment variable: `NODE_VERSION=22`
- Environment variable: `PORT=5173`
- Environment variable: `BASE_PATH=/`

If Cloudflare's settings UI does not show an install-command field, leave its package-manager detection enabled; the repository contains `pnpm-lock.yaml` and `pnpm-workspace.yaml`.

## Important notes
- Do not use Cloudflare's Direct Upload with this source ZIP. Direct Upload expects the built output folder.
- The dashboard and Quest WebXR scene run in the browser.
- The PS5 status checker is only a network-status UI for a separately running local bridge service. Hosting this website does not create a PS5 bridge or make a Quest identify as PSVR2.
- The app's status checker expects an HTTPS URL with an `/api/status` endpoint that returns JSON identifying `service: "quest2ps5-local-bridge"`. No such local bridge service is included as a working PS5 integration.
