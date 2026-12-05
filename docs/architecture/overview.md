# Architecture Overview

## Components
```
Android app (Capacitor)  ─┐
                           ├─► Cloudflare Pages (static web build, dist/)
Browser (web build)      ─┘          │
                                      ▼
                        public/_redirects + functions/api/[[path]].ts
                                      │  (proxy /api/* )
                                      ▼
                        Cloudflare Worker (Hono + Drizzle)  ──►  D1 database (pos-db)
                                      │
                                      ▼
                        Bluetooth thermal printer (via Android Kotlin plugin)
```

- **Frontend**: single-page React app (`src/App.tsx`, ~4,900 lines), state in `src/store.ts`, API calls via React Query hooks in `src/api.ts`, types in `src/types.ts`.
- **Backend**: one Hono app in `worker/src/index.ts` (~1,980 lines), Drizzle ORM table definitions in the same file, migrations in `worker/migrations/`.
- **Android**: Capacitor wraps the web build; a custom Kotlin plugin (`BluetoothPrinterPlugin.kt`) handles receipt printing over Bluetooth, since no JS Bluetooth printing library covers ESC/POS thermal printers well.
- **Web deploy**: Cloudflare Pages serves `dist/`; `functions/api/[[path]].ts` is a Pages Function that forwards `/api/*` requests to the Worker.

## Request flow (checkout example)
1. Cashier builds a cart in the React app (client-side state only).
2. On Checkout, the app sends `POST /sales` with an idempotency key, line items, prices and payment info.
3. The Worker recomputes discounts server-side, inserts the sale + line items + payments in one transaction, and returns a receipt.
4. The app prints the receipt via the Bluetooth plugin and reflects the new sale in local UI state.

## Key architectural choices
- **Everything in one Worker file** rather than split modules — simple for a single-location POS, harder to navigate as it grows (see ADR #2).
- **Online-only** — no offline queue or service worker; an internet outage stops sales (see ADR #9 and known-issues.md #20).
- **PIN-based auth**, not passwords — matches a shared-tablet retail environment (see ADR #5).
- **Sales are immutable snapshots** — item names/prices are copied onto the sale at checkout time so historical reports don't change when the menu changes later (see ADR #6).

See [adr/README.md](../adr/README.md) for the full list of inferred decisions to confirm with the team.
