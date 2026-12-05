# Admin Guide (outline)

*Purpose: managing the store in the app. 🟡 Outline derived from the app's features; add screenshots and confirm wording with the store.*

## Dashboard
Daily/period KPIs and the **Detailed Report** (daily, weekly, monthly, yearly): total sales, transactions, average sale, discounts, void/refund/edited/deleted counts, payment breakdown.

## Shifts
- **Open** with starting float; **close** with counted cash and notes. Only one shift can be open.
- Review cash drops and cash-ins; compare drawer to: float + cash sales + cash-ins − drops.

## Menu
- **Categories:** order (up/down), rename, and **disable discounts** for a category.
- **Items:** name, category, options. Each option has a **kind** — *size* (drinks), *variant* (flavours) or *add-on* — and **stock units** (how many physical pieces one order uses; drives unit reports).
- **Add-ons:** price, availability, assign to **one or more categories**.
- **Availability** toggle marks an item "86'd" (sold out) and removes it from the POS item grid; add-ons have the same Available/Unavailable toggle. Deleting an item hides it from the POS but keeps sales history.

## Employees
Add staff (name, role, 6-digit PIN), change role, deactivate, reset PIN. You cannot remove yourself. Deactivation logs the user out at once. Use unique PINs; change the default admin PIN.

## Settings
Store name/address/contact and receipt footer (printed on receipts). **SC and PWD discount amounts are fixed pesos per line**, not percentages.

## Sales corrections
- **Void** or **refund** (whole sale only) — reason + manager PIN. Both are audited.
- **Edit** — change note, payment split or tendered amount; totals can't change.
- Voided sales cannot be edited.

## Audit log
Admin → Audit: who did what, when, with old/new values and reason. Review weekly.

## Dangerous: purge all sales
Settings → purge. Deletes **all** sales, shifts and cash drops and resets receipt numbers. Use only to clear test data before go-live, after exporting reports.
