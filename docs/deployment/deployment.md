# Deployment & Release Guide

*Purpose: how to ship the backend, the web build and the Android APK.*

## Prerequisites
- Node.js + npm, a Cloudflare account with access to the `pos-worker` Worker and `pos-db` D1 database (`wrangler login`).
- For APK builds: Android Studio / Android SDK (compileSdk 36), JDK compatible with the Gradle wrapper, a release **signing key** (not in the repo — locate it and document where it is kept).

## 1. First-time backend setup
```bash
cd worker
npm install
npx wrangler d1 create pos-db                 # only if the DB does not exist; copy the id into wrangler.toml
npm run db:migrate:remote                     # applies migrations/0001…0008
npx wrangler secret put SETUP_KEY             # choose a long random value
npx wrangler deploy
curl "https://<worker-url>/api/init?setup_key=<SETUP_KEY>"
```
`/api/init` creates the user **Admin** with PIN **123456** only if no users exist. Log in and change the PIN immediately (Admin → Employees → reset PIN).

## 2. Deploy backend changes
```bash
cd worker
npx wrangler deploy        # same as `npm run deploy`
```
If the change needs a schema update, **apply the migration first**, then deploy code that uses it (old and new code overlap briefly; migrations 0002/0003 were written for this).

### Database migrations
```bash
cd worker
npx wrangler d1 export pos-db --remote --output backup.sql   # ALWAYS back up first
npm run db:migrate:local                                       # test locally
npm run db:migrate:remote                                      # apply to production
```
- Add new files as `migrations/NNNN_description.sql` (next is `0009`).
- `backup*.sql` is git-ignored — store backups somewhere safe, not in the repo.

## 3. Web build (Cloudflare Pages)
```bash
npm install
npm run build              # tsc && vite build → dist/
```
- `VITE_API_URL` must point at the worker, e.g. `https://pos-worker.mangowarrior-pos.workers.dev/api` (`.env.example`).
- `public/_redirects` proxies `/api/*` to the worker and falls back to `/index.html`; `public/_headers` sets one-year immutable caching on `/assets/*`.
- `functions/api/[[path]].ts` is a Pages Function that also forwards `/api/*` to the worker (hard-coded URL).
- `dist/` is committed to the repo; rebuild before committing if you rely on it.

## 4. Android APK release
```bash
npm run build
npx cap sync android
cd android
./gradlew clean assembleRelease      # Windows: .\gradlew clean assembleRelease
```
Output: `android/app/build/outputs/apk/release/app-release.apk`

Before each release:
1. Bump `versionCode` and `versionName` in `android/app/build.gradle`.
2. Confirm `capacitor.config.ts` `server.url` block is **commented out** (otherwise the app loads a dev server).
3. Confirm `webContentsDebuggingEnabled: false`.
4. Install on a test tablet, verify: login, checkout, receipt print, shift open/close.

Package: `com.mwpos.app`, minSdk 24 (Android 7). Cleartext HTTP is allowed only for LAN/localhost; everything else must be HTTPS.

### Local device testing against Vite
Uncomment `server.url` in `capacitor.config.ts` with your PC's LAN IP, run `npm run dev`, then `npx cap run android`. Revert before releasing.

## CORS allow-list (optional hardening)
The worker reads an optional `ALLOWED_ORIGINS` env var (comma-separated). If unset, CORS stays open (`*`). To lock it down, add under `[vars]` in `worker/wrangler.toml`:
```
ALLOWED_ORIGINS = "https://<your-pages-domain>,https://localhost,capacitor://localhost"
```
then `npx wrangler deploy`, and test login from the Android app immediately — that origin is the one most likely to be wrong.

## Release checklist
- [ ] Backup D1 export taken
- [ ] Migrations applied (if any)
- [ ] `npx wrangler deploy` succeeded
- [ ] Web build deployed / APK built from a clean checkout
- [ ] Version bumped and tagged in git
- [ ] Smoke test on a real device + printer
- [ ] Rollback plan noted (previous worker version via `wrangler rollback`; previous APK retained)

*Source of truth: `README.md`, `worker/package.json`, `worker/wrangler.toml`, `capacitor.config.ts`, `android/app/build.gradle`.*
