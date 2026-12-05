# Development Setup

*Purpose: get the frontend and worker running locally.*

## Repo map
```
src/                 React app (App.tsx, store.ts, api.ts, types.ts, thermalPrint.ts)
worker/              Cloudflare Worker (src/index.ts, migrations/, wrangler.toml)
functions/api/       Pages Function proxy
android/             Capacitor Android project + Kotlin printer plugin
public/ , dist/      Static assets / committed build output
docs/                This documentation
```

## Run locally
```bash
# Terminal 1 — backend with a local D1
cd worker
npm install
npm run db:migrate:local
npx wrangler dev                 # http://localhost:8787
# seed the first admin (needs SETUP_KEY; for local dev put it in worker/.dev.vars: SETUP_KEY=dev)
curl "http://localhost:8787/api/init?setup_key=dev"

# Terminal 2 — frontend
cd ..
npm install
npm run dev                      # Vite; /api is proxied to VITE_API_URL or http://localhost:8787
```
Log in as **Admin / 123456**.

> If `VITE_API_URL` is set in `.env` to the production worker, `npm run dev` will talk to **production data**. Unset it (or point it to localhost) for local work.

## Scripts
| Where | Command | Purpose |
|---|---|---|
| root | `npm run dev` / `build` / `preview` | Vite dev, type-check + build, preview |
| worker | `npm run dev` / `deploy` | `wrangler dev` / `wrangler deploy` |
| worker | `db:migrate:local` / `db:migrate:remote` / `db:create` | D1 migrations |

## Conventions observed in the code
- All money is rounded to 2 decimals with `Math.round(x * 100) / 100`; compare totals in centavos.
- New API route → add handler in `worker/src/index.ts`, enforce role inside the handler, write an audit entry for sensitive changes, add a React Query hook in `src/api.ts`, update [api/reference.md](../api/reference.md).
- Schema change → new migration file **and** update the Drizzle table definition in `worker/src/index.ts`.
- Dates from the UI are Manila days; use `manilaToUTC` on the server for range queries.
- Production builds strip `console.*` (`esbuild.drop`).

## Quality gaps to be aware of
There are no automated tests and no CI workflow. `eslint.config.js` exists but ESLint is not a dependency and there is no `lint` script. Type checking happens only as part of `npm run build` (`tsc`). See [known-issues.md](../known-issues.md).
