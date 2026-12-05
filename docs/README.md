# MW-POS Documentation

This is the documentation set for MW-POS: a point-of-sale app for a small food business, built as a React/Vite web app packaged for Android with Capacitor, talking to a Cloudflare Worker (Hono + Drizzle) backed by a D1 database, printing receipts through a custom Kotlin Bluetooth plugin.

Reference docs below are derived from the code. Guides and the runbook are outlines that need store-specific input (policies, screenshots) — marked 🟡.

## Contents

- [Architecture overview](architecture/overview.md)
- [Architecture Decision Records](adr/README.md)
- [API reference](api/reference.md)
- [Database schema](database/schema.md)
- [Business rules: sales & discounts](business-rules/sales-and-discounts.md)
- [Security: access & audit](security/access-and-audit.md)
- [Hardware: thermal printer](hardware/thermal-printer.md)
- [Deployment & release guide](deployment/deployment.md)
- [Development setup](development/setup.md)
- [Operations runbook](operations/runbook.md) 🟡
- [Cashier guide](user-guides/cashier-guide.md) 🟡
- [Admin guide](user-guides/admin-guide.md) 🟡
- [Known issues & documentation gaps](known-issues.md)

Start with known-issues.md if you only read one file — it lists what's unfinished, risky, or needs a decision from the team.
