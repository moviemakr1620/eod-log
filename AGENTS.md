# EOD Log

Mobile-first "End of Day" crew log: hours per person, expenses with receipts, weekly summary email, optional Google Drive (EOD PDFs + receipts) and Google Calendar. One container: Node + SQLite. Global rules are in `~/.grok/AGENTS.md`; this file adds repo specifics.

## Stack
- Node >= 20 (Docker uses 22), Express 5, better-sqlite3, multer, nodemailer, pdfkit. CommonJS. Server-rendered HTML in `src/views.js`; vanilla JS/CSS in `public/` (no framework, no build step).
- Entry `src/server.js`. DB + migrations in `src/db.js` (PRAGMA `user_version`, currently 4). Data dir `/data` (`eod.sqlite`, `uploads/`, `.session-secret`).
- Port: container 8080, published as host `${EOD_PORT:-7240}` via `ports:`.

## Run / test / build
- Install: `npm ci`. Dev: `npm run dev` (DATA_DIR=./data, APP_PASSWORD=dev, node --watch).
- Unit tests: `npm test` (`node --test test/*.test.js`). Run before every commit.
- Extra checks need a running server (see headers in `scripts/`): `scripts/e2e.mjs` (BASE, APP_PASSWORD, ADMIN_PASSWORD), `scripts/browser-test.mjs` (Playwright, iPhone/Pixel), `scripts/contrast.mjs` (WCAG AA, light+dark), `scripts/screenshots.mjs` (390x844 into `preview/`), `scripts/mock-google.mjs` (fake Google endpoints for tests). Playwright/puppeteer live outside the project via `TOOLS_DIR`, not in package.json.
- Docker: `docker compose build && docker compose up -d`; Portainer uses `docker-compose.portainer.yml` (prebuilt GHCR image).

## Version
- Stored in `package.json` `version` (currently 1.0.0). Bump patch for fixes, minor for features on every change. Nothing else stores it today; if you add a UI version display, show plain `vX.Y.Z` only.

## Release flow
Push to `main` (or `v*` tag) -> `.github/workflows/docker-publish.yml` builds amd64+arm64 -> `ghcr.io/moviemakr1620/eod-log` tags `latest`, short SHA, semver on tags -> Portainer "Update the stack" with Re-pull image. Verify with `gh run list --limit 3` / `gh run watch`. A docs-only push still publishes a new `:latest`.

## Rules specific to this repo
- Mobile-first, phone-sized UI (390px). Keep tap targets large, keep light/dark themes both AA-contrast (`scripts/contrast.mjs`).
- Never commit `.env`, passwords, SMTP credentials, OAuth client secrets or tokens. Only `.env.example` placeholders. Don't log secrets.
- Existing data must keep working: `/data/eod.sqlite` schema changes are additive migrations bumping `user_version`; receipts under `/data/uploads/` and the Drive/Calendar sync state must survive. Don't rename env vars, the volume `eod-data`, or the data paths.
- Keep the hardening in compose (`read_only`, `cap_drop: ALL`, `no-new-privileges`) and `ports:` (not `expose:`).
- Update `README.md` when env vars, ports or behavior change.
