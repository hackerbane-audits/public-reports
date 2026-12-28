# HACK-AR-2026-BASETEN-TRUSS — Baseten Truss (`basetenlabs/truss`)

- **Date:** 2026-09-07
- **Domain:** ML Packaging · Dockerfile Build Security
- **Reviewed Revision:** Merged `PR #2616` and `PR #2627`
- **Findings Summary:** 0 Critical · 1 High · 1 Medium · 0 Low · 1 Info
- **Full Report:** [PDF](../reports/2026/hackerbane-HACK-AR-2026-baseten-truss.pdf) · [Web Edition on hackerbane.com](https://hackerbane.com/reports/hackerbane-HACK-AR-2026-baseten-truss.html)
- **Interactive Walkthrough:** [Baseten Truss Dockerfile injection case study](https://hackerbane.com/case-studies/baseten-truss-dockerfile-injection)

## Key Technical Findings

- Build-time shell injection in generated `external_data` Dockerfile commands via unquoted download URLs and paths (High).
- Windows container path normalization bug in generated build steps (Medium).
- Both fixes merged upstream across `PR #2616` and `PR #2627`.

## Related Security Audit Scopes

- [Python and AI security audit](https://hackerbane.com/languages/python)
- [AI security audits](https://hackerbane.com/ai)
- [Secure code review](https://hackerbane.com/secure-code-review)

---

Published by **[Hackerbane](https://hackerbane.com)** — [Methodology](https://hackerbane.com/method) · [All Reports](https://hackerbane.com/reports) · [Request an Audit](https://hackerbane.com/request)
