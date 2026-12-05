# Architecture Decision Records

*Purpose: record why things are the way they are. The decisions below were **inferred from code and comments** — confirm each with the team, then convert it into a numbered ADR file (`NNNN-title.md`: Context · Decision · Consequences).*

| # | Decision (inferred) | Evidence | To confirm |
|---|---|---|---|
| 1 | Cloudflare Workers + D1 as the backend | `wrangler.toml` | Cost/latency vs alternatives; single-region implications |
| 2 | Hono + Drizzle in a single `index.ts` | `worker/src/index.ts` | Plan to split by module as it grows |
| 3 | Capacitor Android app instead of a native app or pure PWA | `capacitor.config.ts` | Why not iOS; PWA limits on Bluetooth printing |
| 4 | Custom Kotlin Bluetooth plugin for printing | `BluetoothPrinterPlugin.kt` | Why not a community plugin |
| 5 | Numeric PIN auth with per-user lockout, not passwords | auth routes | Acceptable for the threat model? |
| 6 | Sales stored as immutable snapshots with soft-reference IDs | schema, 0008 | Retention/archival policy |
| 7 | Idempotency key per cart for checkout | `POST /sales` | Offline queue plans |
| 8 | SC/PWD discounts as a fixed peso amount | `scAmt/pwdAmt` comment | Legal/accounting sign-off |
| 9 | Online-only operation | no service worker or queue | Store internet reliability |
| 10 | Manila timezone hard-coded as UTC+8 | `manilaToUTC`, receipt counter | Fine for PH; blocks multi-region use |
