# HACK-AR-2026-RETH-EIP-7928 — Paradigm reth (`paradigmxyz/reth`)

- **Date:** 2026-09-20
- **Domain:** Rust Ethereum Client · EIP-7928 BALs
- **Reviewed Revision:** `1136e1140023de2468e395a2633cf90cd3d03780`
- **Findings Summary:** 0 Critical · 1 High · 1 Medium · 2 Low · 7 Info
- **Full Report:** [PDF](../reports/2026/hackerbane-HACK-AR-2026-reth-eip-7928.pdf) · [Web Edition on hackerbane.com](https://hackerbane.com/reports/hackerbane-HACK-AR-2026-reth-eip-7928.html)
- **Interactive Walkthrough:** [reth EIP-7928 case study](https://hackerbane.com/case-studies/reth-eip-7928)

## Key Technical Findings

- `HACK-RETH-01` (High): System calls accepted blocks when an EIP-7002, EIP-7251, or EIP-8282 predeploy had empty bytecode, diverging from EELS and `go-ethereum`.
- `HACK-RETH-02` (Medium): `BalWrites` netted a second same-index commit against the wrong baseline.
- Covered `engine tree`, `eth/71` wire decode bounds, `alloy-evm` system calls, and `revm` BAL writes.

## Related Security Audit Scopes

- [Rust smart contract and systems audit](https://hackerbane.com/languages/rust)
- [Ethereum security audit](https://hackerbane.com/ecosystems/ethereum)
- [Blockchain infrastructure audit](https://hackerbane.com/blockchain-infrastructure-audit)

---

Published by **[Hackerbane](https://hackerbane.com)** — [Methodology](https://hackerbane.com/method) · [All Reports](https://hackerbane.com/reports) · [Request an Audit](https://hackerbane.com/request)
