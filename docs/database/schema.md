# Database Schema

D1 (SQLite) database `pos-db`. Table definitions live as Drizzle schema inside `worker/src/index.ts`; migrations are plain SQL in `worker/migrations/`, applied in order.

## Migration history
| File | What it adds |
|---|---|
| `0001_init.sql` | Base schema: users, categories, items, item options, add-ons, sales, sale items, payments, shifts, cash drops, settings, audit log. |
| `0002_add_addon_categories.sql` | Add-on ↔ category assignment (originally single category). |
| `0003_addon_multi_category.sql` | Extends add-ons to multiple categories. |
| `0004_category_discount_disabled.sql` | `discount_disabled` flag on categories. |
| `0005_discount_type_p15_p100.sql` | Adds discount type codes including `p15` (confusingly, this applies a **20%** discount — naming predates a rate change; see known-issues.md #10). |
| `0006_discount_type_p10.sql` | Adds the –₱10 flat discount type. |
| `0007_cash_drop_type.sql` | Distinguishes cash-drop vs cash-in transactions. |
| `0008_variants_stock_units.sql` | Adds `stock_units` to item options; backfills by category name (`Rice Meals`, `Snacks`, `Add-ons`) — fragile if those category names change (known-issues.md #19). |

A stray duplicate of `0002_add_addon_categories.sql` existed at the repo root; it has been removed as part of hygiene cleanup (it is not referenced by the migration runner).

## Core tables (as of migration 0008)
- **users** — id, name, role (`crew`/`admin`), `pin_hash` (PBKDF2), `pin_attempts`, lockout timestamp, active flag.
- **categories** — id, name, sort order, `discount_disabled`.
- **items** — id, category_id, name, availability flag (`is_available`), soft-delete flag.
- **item_options** — item_id, kind (`size` / `variant` / `add-on`), name, price, `stock_units`.
- **addons** — id, name, price, availability; joined to categories via an addon–category table (multi-category since migration 0003).
- **sales** — id, receipt number (sequential, Manila-day scoped), shift_id (nullable — see known-issues.md #16), subtotal, discount, total, status (`completed` / `void` / `refunded`; `soft_deleted` exists in the enum/reporting but no endpoint sets it — known-issues.md #12), idempotency key, `sale_type` (`normal` / `missed`), timestamps.
- **sale_items** — sale_id, item name/price **snapshotted at sale time** (not a live foreign key to items), qty, option selections, `stock_units` captured but not applied to inventory.
- **payments** — sale_id, method (`cash`/`gcash`/`maya`), amount; a sale can have multiple payment rows (split payment).
- **shifts** — id, opened_by, starting float, closed_by, closing_cash, notes, opened_at/closed_at.
- **cash_drops** — shift_id, type (`drop` / `cash_in`), amount, reason, user.
- **settings** — single row: store name/address/contact, receipt footer, SC/PWD discount amounts (flat pesos — see business-rules doc).
- **audit_log** — actor, action, entity, old/new values (JSON), reason, timestamp. Covers sale void/refund/edit, reprint, purge. Does **not** cover menu/category/add-on/inventory edits or logins.
- **held_orders** — cart snapshot, created_at (expires after 1 hour, cleaned on list), global across users.
- **inventory** tables exist (items, transactions) but are not wired into the sale flow.

## Conventions
- All money values are rounded to 2 decimals (`Math.round(x * 100) / 100`); compare totals in centavos to avoid float drift.
- Dates entered in the UI are Manila local days; `manilaToUTC` on the server converts for range queries (Manila = UTC+8, hard-coded — see ADR #10).
- Schema changes require **both** a new migration file and an update to the Drizzle table definition in `worker/src/index.ts` — these are not auto-synced.
