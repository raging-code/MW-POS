# API Reference

Base path: `/api` (proxied from the web build and from the Android app to the Worker).
Auth: session token from `POST /auth/login`, sent however `src/api.ts` attaches it (checked by middleware on every route except the ones marked **public** below).

Role levels referenced below: **crew**, **admin**. Some routes additionally require a **manager PIN** confirmation from the UI (void, refund, reprint) — this is a client-side prompt backed by `POST /auth/verify-pin`, not a separate auth system.

## Auth
| Method & path | Who | Notes |
|---|---|---|
| `GET /auth/users` | **public** | Lists active users (id, name, role) for the login picker. Enables PIN-guessing reconnaissance; rate-limited to 5 attempts / 15 min per user. |
| `POST /auth/login` | public | `{ user_id, pin }` → session token, 12h expiry, no refresh. |
| `POST /auth/logout` | any | Invalidates the session. |
| `GET /auth/me` | any | Current user from session. |
| `POST /auth/verify-pin` | any | Used for manager-PIN confirmations in the UI (void/refund/reprint). |

## Users (admin)
`GET /users` · `POST /users` · `PUT /users/:id` · `DELETE /users/:id` · `POST /users/:id/reset-pin`
Create/edit staff (name, role, 6-digit PIN), deactivate, reset PIN. Deactivation should log the user out at once (session check on next request).

## Menu
| Method & path | Who | Notes |
|---|---|---|
| `GET /menu` | any | Categories, items, options, add-ons. |
| `POST/PUT/DELETE /menu/categories` | admin | Includes `/reorder` for up/down ordering and a `discount_disabled` flag per category. |
| `POST/PUT/DELETE /menu/items` | admin | Item has a category, options (kind: size / variant / add-on) with `stock_units`. |
| `PUT /menu/items/:id/availability` | admin | Toggles "86'd" (sold out); does not delete. |
| `GET/POST/PUT/DELETE /menu/addons` | admin | Add-ons can be assigned to one or more categories. |

## Shifts
`GET /shifts/current` · `POST /shifts` (open) · `PUT /shifts/:id/close` · `POST /shifts/:id/cash-drop` · `POST /shifts/:id/cash-in`
Only one shift should be open at a time — enforced in application code, not a DB constraint (see known-issues.md #16).

## Held orders
`GET/POST/PUT/DELETE /held-orders` — global across users/devices; expire after 1 hour; cleanup happens on list, not on a schedule.

## Sales
| Method & path | Who | Notes |
|---|---|---|
| `POST /sales` | crew/admin | Checkout. Takes an idempotency key — retrying with the same key returns the original receipt (`duplicate: true`) instead of double-charging. Server recomputes discounts but currently trusts client-supplied `base_price`/`addon_price`/`qty` (known-issues.md #9). |
| `GET /sales` | any | List with filters (date, status). |
| `POST /sales/missed` | admin | Records a sale that was rung up outside the system (requires a reason). **No UI calls this endpoint yet.** |
| `PUT /sales/:id` | admin | Edit payment split / tendered amount / note. Total must stay equal. Audited as `edit_sale`. |
| `GET /sales/:id` | any | Sale detail. |
| `POST /sales/:id/void` | admin | Requires reason + manager PIN. Whole sale only — no partial void (known-issues.md #11). |
| `POST /sales/:id/refund` | admin | Same shape as void. |
| `POST /sales/purge-all` | admin | Deletes all sales, shifts, cash drops; resets receipt numbers. Irreversible. |
| `POST /sales/:id/reprint` | admin (PIN) | Logged every time. |

## Reports
`GET /reports/sales` · `GET /reports/sales-detailed` · `GET /reports/sales-by-item`
Daily/weekly/monthly/yearly rollups: totals, transaction count, average sale, discounts given, void/refund/edit/delete counts, payment method breakdown, per-item unit sales.

## Settings
`GET /settings` · `PUT /settings` (admin) — store name/address/contact, receipt footer, SC/PWD discount amounts (fixed pesos, not percentages — see business-rules doc).

## Inventory
`GET /inventory` · `POST /inventory/items` · `POST /inventory/transactions`
Exists in the API; **no UI screen uses it yet**, and sales do not decrement stock even though each sale line captures `stock_units` (known-issues.md #14).

## Audit
`GET /audit-logs` (admin) — sale edits, voids, refunds, reprints, purge events, with old/new values and reason. Menu/category/add-on/inventory changes and logins are **not** currently audited (known-issues.md #7).

## Setup
`GET /init?setup_key=...` — one-time: creates the **Admin** user with PIN **123456** only if no users exist yet. Requires the `SETUP_KEY` secret set via `wrangler secret put`.
