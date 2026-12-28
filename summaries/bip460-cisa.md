# HACK-AR-2026-BIP460-CISA — Bitcoin Core (`bitcoin/bitcoin` PR #36122)

- **Date:** 2026-09-15
- **Domain:** Bitcoin Consensus · BIP 460 CISA
- **Reviewed Revision:** `224e15fd891334f0a2fb924d2ac60bc08ed9e4f3`
- **Findings Summary:** 0 Critical · 1 High · 4 Medium · 2 Low · 5 Info
- **Full Report:** [PDF](../reports/2026/hackerbane-HACK-AR-2026-bip460-cisa.pdf) · [Web Edition on hackerbane.com](https://hackerbane.com/reports/hackerbane-HACK-AR-2026-bip460-cisa.html)
- **Interactive Walkthrough:** [Bitcoin Core BIP 460 CISA case study](https://hackerbane.com/case-studies/bitcoin-core-bip460-cisa)

## Key Technical Findings

- Dummy-marker `VerifyScript` completion issue affecting BIP 460 cross-input signature aggregation.
- PSBT merge conflict and `secnonce` handling risks identified in signing flows.
- 12 total findings across script verification, PSBT serialization, and aggregation state transitions.

## Related Security Audit Scopes

- [Bitcoin protocol and Layer 2 audit](https://hackerbane.com/ecosystems/bitcoin)
- [C++ security audit](https://hackerbane.com/languages/cpp)
- [Blockchain infrastructure audit](https://hackerbane.com/blockchain-infrastructure-audit)

---

Published by **[Hackerbane](https://hackerbane.com)** — [Methodology](https://hackerbane.com/method) · [All Reports](https://hackerbane.com/reports) · [Request an Audit](https://hackerbane.com/request)
