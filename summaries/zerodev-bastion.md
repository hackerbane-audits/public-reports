# HACK-AR-2026-ZERODEV-BASTION — ZeroDev Bastion (`zerodevapp/bastion`)

- **Date:** 2026-09-16
- **Domain:** EIP-7702 Session Wallet & Factory
- **Reviewed Revision:** `fb1e67edf5b956a1fb2b56b1ea4faaad194d1ccc`
- **Findings Summary:** 0 Critical · 2 High · 1 Medium · 2 Low · 2 Info
- **Full Report:** [PDF](../reports/2026/hackerbane-HACK-AR-2026-zerodev-bastion.pdf) · [Web Edition on hackerbane.com](https://hackerbane.com/reports/hackerbane-HACK-AR-2026-zerodev-bastion.html)
- **Interactive Walkthrough:** [ZeroDev Bastion EIP-7702 case study](https://hackerbane.com/case-studies/zerodev-bastion-sessions)

## Key Technical Findings

- `HIGH-01` (High): Replaying `checkSig` refilled the session budget back to the signed allowance.
- `HIGH-02` (High): Reusing a signature with a mutated approval overwrote the session operator.
- `MED-01` (Medium): Caller-chosen `chainId` (including `0`) wrote a second spendable session row across chains.

## Related Security Audit Scopes

- [Solidity smart contract audit](https://hackerbane.com/languages/solidity)
- [Ethereum security audit](https://hackerbane.com/ecosystems/ethereum)
- [AI agent wallet security](https://hackerbane.com/ai-agent-wallet-security)

---

Published by **[Hackerbane](https://hackerbane.com)** — [Methodology](https://hackerbane.com/method) · [All Reports](https://hackerbane.com/reports) · [Request an Audit](https://hackerbane.com/request)
