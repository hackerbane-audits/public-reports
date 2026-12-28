# HACK-AR-2026-SHIPFOX — Shipfox (`ShipfoxHQ/shipfox`)

- **Date:** 2026-10-22
- **Domain:** AI Agents, Webhooks & Git Checkout
- **Reviewed Revision:** `04613493d09b15b2ee5e8399d2535a6c2c664f3d`
- **Findings Summary:** 1 Critical · 2 High · 1 Medium · 0 Low · 0 Info
- **Full Report:** [PDF](../reports/2026/hackerbane-HACK-AR-2026-shipfox.pdf) · [Web Edition on hackerbane.com](https://hackerbane.com/reports/hackerbane-HACK-AR-2026-shipfox.html)
- **Interactive Walkthrough:** [Shipfox agent security case study](https://hackerbane.com/case-studies/shipfox-agent-security)

## Key Technical Findings

- Token exfiltration path in GitHub Octokit agent tools.
- Unsigned Jira webhook request handling allowing forged triggers.
- Argument / option injection in `git fetch` checkout handling.
- Revoked workspace invitation token bug — all four primary fixes merged on `main`.

## Related Security Audit Scopes

- [AI agent security audit](https://hackerbane.com/ai-agent-security-audit)
- [TypeScript and Node.js security audit](https://hackerbane.com/languages/typescript)
- [Rust smart contract and systems audit](https://hackerbane.com/languages/rust)

---

Published by **[Hackerbane](https://hackerbane.com)** — [Methodology](https://hackerbane.com/method) · [All Reports](https://hackerbane.com/reports) · [Request an Audit](https://hackerbane.com/request)
