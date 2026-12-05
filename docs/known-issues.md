# Known Issues & Documentation Gaps

*Purpose: things found while analysing the repo that need an owner. Ordered by priority. Each item cites where to look.*

## Security / data protection
1. **Default admin PIN `123456`.** `/api/init` seeds it; nothing forces a change. *(worker `/api/init`)*
2. **CORS defaults to `origin: '*'`** unless `ALLOWED_ORIGINS` is set. Restrict to your Pages domain and `capacitor://`/`https://localhost` origins. *(worker middleware; already configurable — see deployment.md)*
3. **Session token stored in `localStorage`** and sessions are 12 h with no refresh or device binding. *(`store.ts`, login route)*
4. **`GET /auth/users` is public** and lists every active staff name, ID and role. Needed for the login picker, but it enables targeted PIN guessing (rate-limited to 5/15 min per user). *(auth routes)*
5. **Purge-all** has only an admin role check and a reason string server-side (the UI adds a confirm-text step). *(worker `/sales/purge-all`)*
6. **Identifiers committed:** Cloudflare `account_id`, D1 `database_id`, and the worker URL are in `wrangler.toml`, `.env.example`, `functions/api/[[path]].ts`. Not credentials, but avoid making the repo public. Confirm no real `.env` was ever committed.
7. **Audit gaps:** logins are not audited. (Menu/category/add-on changes were already audited; inventory changes are audited as of `patch-hardening.mjs`.)
8. **Crew can read all held orders and settings.**

## Correctness / behaviour
9. **Server trusts client prices.** Discounts are recomputed, but `base_price`, `addon_price`, `qty` and names come from the client; the server does not verify them against `item_sizes`/`addons`. A modified client could undercharge. *(worker `POST /sales`)*
10. **Naming mismatches.** `sc_discount_pct`/`pwd_discount_pct` are peso amounts; `p15` is 20%. Safe but confusing — consider renaming via migration. *(business rules doc)*
11. **Partial void/refund is not implemented.** The "Selected Items" tab is disabled; the modal still contains item-selection code and sends `item_indices`, which the server ignores. *(`PartialActionModal`)*
12. **`soft_deleted` status** exists in schema and reports, but no endpoint produces it.
13. **Void/refund don't reverse shift cash or inventory.** Cash expected-in-drawer is a manual calculation; there is no over/short report.
14. **Inventory API has no UI**, and sales do not decrement stock, even though `stock_units` is captured per sale line.
15. **`POST /sales/missed` has no UI.**
16. **Single-open-shift rule** is enforced only in code (race possible); `shift_id` on a sale is optional, so sales can exist outside any shift.
17. **Held orders** are global (any user, any device) and cleaned only when listed.
18. **Receipt counter is not rolled back** if the batch insert fails after the counter increments (gaps in numbering are possible).
19. **Migration 0008 backfill depends on category names** (`Rice Meals`, `Snacks`, `Add-ons`).
20. **Online-only:** no offline queue — an internet outage stops sales.

## Repo hygiene
21. No automated tests, no CI, no lint script (ESLint config present but not installed).
22. `src/App.tsx` is ~4,900 lines in one file; `worker/src/index.ts` is ~1,980 lines.
23. Duplicate/stale files may reappear if reintroduced by a merge: `vite.config.js` + `vite.config.d.ts` alongside `vite.config.ts`, `tsconfig*.tsbuildinfo`, and a committed `dist/`.
24. Android release folder `android/app/release/` can accumulate build artefacts (baseline profiles) that should not be versioned — check it's still untracked after each release.

## Documentation still needed from the team
- Store policies: discount eligibility/ID checks, void/refund approval, cash-over/short tolerance.
- Backup ownership, location, retention and a tested restore.
- Where the Android release signing key lives and who holds it.
- Screenshots for the user guides; Tagalog versions if crew prefer them.
- Hardware list (tablet model, printer model, router) and supplier contacts.
