<!-- patched-by: patch-hygiene -->
# MW POS (MangoWarrior)

Point-of-sale system: React + Vite web app, packaged for Android with Capacitor,
backed by a Cloudflare Worker (Hono + Drizzle) and a D1 database. Receipts print
to a Bluetooth ESC/POS thermal printer.

**Full documentation: [docs/README.md](docs/README.md)**

## Quick commands

```bash
npm install && npm run dev            # frontend (Vite)
cd worker && npm install && npx wrangler dev    # backend on :8787
```

## Deploy backend
```bash
cd worker
npx wrangler deploy
```
Apply DB migrations first when there are new files: `npm run db:migrate:remote`
(back up with `npx wrangler d1 export pos-db --remote --output backup.sql`).

## Release APK
```bash
npm run build
npx cap sync android
cd android
./gradlew clean assembleRelease       # Windows: .\gradlew clean assembleRelease
```
Output: `android/app/build/outputs/apk/release/app-release.apk`
Bump `versionCode`/`versionName` in `android/app/build.gradle` first.
