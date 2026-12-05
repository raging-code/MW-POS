# Security: Access & Audit

## Authentication
- PIN-based login: pick a user from a list, enter a 6-digit PIN (`POST /auth/login`). PINs are stored as PBKDF2 hashes, not plaintext.
- Sessions last **12 hours**, with no refresh mechanism and no device binding.
- The session token is stored in **`localStorage`** on the client (web and the Android WebView), not an httpOnly cookie — readable by any script that runs in that context.
- **5 failed PIN attempts** locks the account for **15 minutes**. An admin resetting the PIN does **not** clear an active lock — it expires on its own.
- If every admin account becomes locked, there is **no in-app recovery path**. Options: wait out the lock, or run `wrangler d1 execute pos-db --remote` directly to clear `pin_attempts` or set a new `pin_hash` (must be generated in the same PBKDF2 format the app uses). This is a gap — document an approved emergency procedure.

## Roles
Two roles: **crew** and **admin**. Role is checked inside each route handler (not via centralized middleware per-route), so a new endpoint must remember to add its own check.

| Capability | Crew | Admin |
|---|---|---|
| Take orders, checkout | ✅ | ✅ |
| Hold/restore orders | ✅ | ✅ |
| Open/close own shift actions (cash drop/in) | ✅ | ✅ |
| View sales list, reprint (with manager PIN) | ✅ (reprint needs admin PIN) | ✅ |
| Void / refund / edit sale | ❌ | ✅ |
| Menu, employees, settings | ❌ | ✅ |
| Audit log, reports | ❌ | ✅ |
| Purge all sales | ❌ | ✅ |

Crew can currently **read** held orders and settings data more broadly than they can act on (known-issues.md #8) — worth tightening if that's not intended.

## Known gaps (see known-issues.md for full detail and code pointers)
- `GET /auth/users` is intentionally public (needed for the login picker) but exposes every active staff name and role, which narrows PIN-guessing targets — mitigated but not eliminated by the per-user rate limit.
- CORS currently defaults to `*` (open to any origin) unless `ALLOWED_ORIGINS` is set in the Worker's environment; this is configurable but not locked down by default.
- The first-run admin account is created with a well-known default PIN (`123456`) via `/api/init`, with nothing in the app forcing a change afterward.
- Menu, category, add-on, and inventory changes, and login events, are **not** written to the audit log — only sale-related actions are.
- The server trusts client-submitted prices/quantities at checkout rather than verifying them against the database (see business-rules doc and known-issues.md #9).

## Audit log coverage
Currently covers: sale void, refund, edit, reprint, and purge-all — each with actor, old/new values (where applicable), reason, and timestamp. Review it under **Admin → Audit**, ideally weekly.
