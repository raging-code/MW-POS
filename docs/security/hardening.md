# Hardening notes

Applied by `patch-hardening.mjs`. None of these change normal behaviour by default.

## Android signing credentials
Release signing values live in `android/keystore.properties` (gitignored) or the env vars
`MWPOS_STORE_FILE`, `MWPOS_STORE_PASSWORD`, `MWPOS_KEY_ALIAS`, `MWPOS_KEY_PASSWORD`.
Copy `android/keystore.properties.example` on a new machine. Back up the keystore file and
rotate the passwords (old ones are in git history).

## Price verification (`PRICE_CHECK` worker var)
`POST /api/sales` compares client-sent `base_price`, `addon_price` and `qty` with `item_sizes`/`addons`.
| value | effect |
|---|---|
| `off` | no check |
| `log` (default) | mismatches are written to the audit log (action `price_mismatch`) and worker logs; sale proceeds |
| `enforce` | mismatching sales are rejected with 409 |

Recommended rollout: run on `log` for 1–2 weeks, review **Audit Logs → price_mismatch**.
Expected benign causes: an admin edited a price/size name while a cashier still had the old menu cached
(menu cache is 5 min). When the log is clean, set `PRICE_CHECK = "enforce"` and `wrangler deploy`.
If the check itself fails, the sale proceeds (verification never blocks selling).

## Default PIN warning
When anyone logs in with `123456` the app shows a warning toast. Change it via Admin → Employees → Reset PIN.

## CORS
Set `ALLOWED_ORIGINS` in `worker/wrangler.toml` (Pages domain, `https://localhost`, `capacitor://localhost`).
Unset = any origin (previous behaviour).

## Audit coverage
Menu, category, add-on, shift, sale, settings and user changes were already audited. Inventory item and
stock changes are now audited too. Logins are not.
