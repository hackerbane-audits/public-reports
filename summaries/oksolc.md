# HACK-AR-2026-OKSOLC — oksolc (`okcontract/oksolc`)

- **Date:** 2026-10-11
- **Domain:** Solidity Compiler, Yul Optimizer & via-IR
- **Reviewed Revision:** `a59339132a1aecc8594a34cbba6b5a1bffbeeca8`
- **Findings Summary:** 1 Critical · 15 High · 3 Medium · 6 Low · 4 Info (23 solved)
- **Full Report:** [PDF](../reports/2026/hackerbane-HACK-AR-2026-oksolc.pdf) · [Web Edition on hackerbane.com](https://hackerbane.com/reports/hackerbane-HACK-AR-2026-oksolc.html)
- **Interactive Walkthrough:** [oksolc Solidity compiler case study](https://hackerbane.com/case-studies/oksolc-solidity-compiler)

## Key Technical Findings

- Differential audit of OKcontract's Zig Solidity compiler against `solc 0.8.36`.
- 29 findings across bytecode generation, Yul lowering, ABI encoding, and optimizer passes (1 Critical, 15 High).
- 23 findings verified solved during remediation.

## Related Security Audit Scopes

- [Yul and EVM bytecode audit](https://hackerbane.com/languages/yul)
- [Solidity smart contract audit](https://hackerbane.com/languages/solidity)
- [Ethereum security audit](https://hackerbane.com/ecosystems/ethereum)

---

Published by **[Hackerbane](https://hackerbane.com)** — [Methodology](https://hackerbane.com/method) · [All Reports](https://hackerbane.com/reports) · [Request an Audit](https://hackerbane.com/request)
