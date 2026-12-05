# Business Rules: Sales & Discounts

## Cart & checkout
- Each tap on a menu item creates a **new cart line** (lines are not auto-merged).
- Items may require a **size** or **variant** option (drinks: size; some items: flavour variant) and offer optional **add-ons**.
- A cart can be **held** (parked) for up to **1 hour**; expired holds disappear and cannot be restored.
- Checkout requires payments (cash / GCash / Maya, or a split across methods) to **equal the total exactly**.
- Checkout is **idempotent**: retrying the same cart (same idempotency key) returns the original sale with `duplicate: true` instead of creating a second one. If checkout appears to fail but may have succeeded, check Sales by receipt number before re-entering the order.
- The server recomputes discount amounts, but **does not currently re-verify** item/add-on prices or quantities against the database — it trusts what the client sends for `base_price`, `addon_price`, and `qty` (known-issues.md #9).

## Discounts
- Available discount types: **Senior Citizen**, **PWD**, **20% Off** (internally coded `p15` — a legacy name; it is not 15%, see known-issues.md #10), **100% Off**, and a flat **–₱10** discount.
- **SC and PWD discounts are a fixed peso amount per line**, configured in Settings — not a percentage, despite the setting field names (`sc_discount_pct` / `pwd_discount_pct`) suggesting otherwise.
- Discounts are applied **per cart line**, not to the whole sale.
- A category can have `discount_disabled` set, which blocks all discount types **except** the flat –₱10 discount.

## Missed sales
- `sale_type = missed` records a sale that was rung through some other means (cash only, no system) after the fact.
- Requires a reason; has no line items, no payment rows. **API only: no UI creates it today** (the UI does display the badge and receipt text for existing ones).

## Sale corrections (admin only)
- **Void** and **Refund** apply to the **whole sale only** — there is no partial void/refund despite UI code for item selection existing (the "Selected Items" tab is disabled; `item_indices` is sent but ignored server-side — known-issues.md #11).
- Both require a reason and manager PIN confirmation, and are written to the audit log.
- **Edit** allows changing the note, payment split, or tendered amount — the **total cannot change**. Audited as `edit_sale`.
- A voided sale cannot subsequently be edited.
- Void/refund do **not** automatically adjust shift cash totals or inventory — "cash expected in drawer" is a manual calculation (starting float + cash sales + cash-ins − drops), and there's no built-in over/short report (known-issues.md #13).

## Receipts & reprints
- A receipt can be reprinted from sale detail; **every reprint requires a manager PIN and is logged**.
- Receipt numbers are sequential per Manila day; if a checkout's batch insert fails after the counter increments, the counter is not rolled back, so gaps in numbering are possible (known-issues.md #18).

## Historical integrity
- Sale line items **snapshot the item name and price at the time of sale** — they do not reference the live menu item. If an item is later deleted or repriced, past sales/reports are unaffected and show the item under "Uncategorized / Deleted Items" only if the item itself was deleted, not if it was just repriced.

## Shifts
- Only one shift should be open at a time (enforced in application logic; a race condition is possible — known-issues.md #16).
- A sale's `shift_id` is optional, so in principle a sale can be recorded with no open shift associated with it.
