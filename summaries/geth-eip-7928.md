# HACK-AR-2026-GETH-EIP-7928 — go-ethereum (`ethereum/go-ethereum`)

- **Date:** 2026-09-22
- **Domain:** Ethereum Execution Client · EIP-7928 BALs
- **Reviewed Revision:** `5b5c9d06810f8dfcc092e8d1c35b34c11fa9b8fe`
- **Findings Summary:** 0 Critical · 2 High · 0 Medium · 1 Low · 2 Info
- **Full Report:** [PDF](../reports/2026/hackerbane-HACK-AR-2026-geth-eip-7928.pdf) · [Web Edition on hackerbane.com](https://hackerbane.com/reports/hackerbane-HACK-AR-2026-geth-eip-7928.html)
- **Interactive Walkthrough:** [go-ethereum EIP-7928 case study](https://hackerbane.com/case-studies/go-ethereum-eip-7928)

## Key Technical Findings

- `HACK-01` (High): Post-execution system calls ran before withdrawals at block access index `n+1`, diverging from the Ethereum Execution Layer Specification (EELS).
- `HACK-02` (High): `Merge` kept only the last write when two post-execution writes shared an index.
- Evaluated Engine API handling, write netting, and consensus parity against EELS.

## Related Security Audit Scopes

- [Go (Golang) security audit](https://hackerbane.com/languages/go)
- [Ethereum security audit](https://hackerbane.com/ecosystems/ethereum)
- [Blockchain infrastructure audit](https://hackerbane.com/blockchain-infrastructure-audit)

---

Published by **[Hackerbane](https://hackerbane.com)** — [Methodology](https://hackerbane.com/method) · [All Reports](https://hackerbane.com/reports) · [Request an Audit](https://hackerbane.com/request)
