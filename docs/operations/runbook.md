# Operations Runbook

*Purpose: what to do day-to-day and when something goes wrong. 🟡 Items marked TODO need the store owner's input.*

## Daily
| When | Who | Action |
|---|---|---|
| Open | Admin | Log in → open shift with starting float |
| During | Crew | Sales; cash drops when the drawer gets heavy; cash-in for change fund — always with a reason |
| Close | Admin | Count drawer → close shift with `closing_cash` and notes → review Detailed Report |

## Weekly / monthly
- Export D1 backup (`npx wrangler d1 export pos-db --remote --output backup-YYYYMMDD.sql`) and store it off-site. TODO: owner of backups, storage location, retention.
- Review **Admin → Audit** for voids, refunds, edits, reprints and purge events.
- Review voided/refunded/edited counts in the Detailed Report.

## Incidents

### Cashier can't log in
- "Too many attempts" → locked for 15 min per user. Wait, or an admin can reset the PIN (does not clear the lock; the lock expires on its own).
- "User inactive" → admin re-activates in Employees.
- All admins locked out → no UI recovery. Options: wait 15 min; or via `wrangler d1 execute pos-db --remote` clear `pin_attempts` / set a new `pin_hash` (generate using the same PBKDF2 format). TODO: document an approved procedure.

### Sale rung up but app shows an error / no receipt
Checkout is idempotent. Retry from the same cart (same key) — if the sale exists you get the original receipt back with `duplicate: true`. Check **Sales** by receipt number before re-entering.

### Customer paid but nothing was rung up
The API supports a *missed sale* record (`POST /sales/missed`, requires a reason, shown as a "MISSED SALE" badge), but **the app has no screen to create one**. Either ring it up as a normal sale with a note, or call the endpoint directly. TODO: decide the standard process.

### Wrong payment method recorded
Admin → Sales → Edit sale → change payment split (total must stay equal). Audited as `edit_sale`.

### Printer problems
See [thermal printer troubleshooting](../hardware/thermal-printer.md#troubleshooting). A receipt can be reprinted from the sale detail; every reprint is logged.

### Menu price changed but old sales look different
They should not: sales snapshot names and prices. If reports show items under "Uncategorized / Deleted Items", the menu item was deleted after the sale.

### Bad deploy
```bash
cd worker && npx wrangler deployments list
npx wrangler rollback            # to previous worker version
```
Schema migrations are not auto-reverted; restore from the backup if a migration was the cause.

### Restore from backup
```bash
npx wrangler d1 execute pos-db --remote --file backup.sql
```
Test on a scratch D1 database first. TODO: verify restore procedure end-to-end.

### Wipe test data before go-live
Admin → Settings → purge all sales (requires reason). Irreversible; menu, users, inventory and settings are kept.

## Contacts / ownership (TODO)
Cloudflare account owner · Android signing key holder · printer supplier · developer on call.
