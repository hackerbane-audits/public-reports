# HACK-AR-2026-DOWGO-PERMISSIONED-ERC3643 - Dowgo (`DOWGO/permissioned-erc3643`)

- **Date:** 2026-12-29
- **Domain:** Permissioned RWA / Uniswap v4 ERC-3643 Hook
- **Reviewed Revision:** `main` @ `7cfee3ee9e6c6fe224c325c6d0c4ad29d62cad9f` (tree `834903661529e4394f8c1f55a004616ed26445bf`)
- **Findings Summary:** 0 Critical · 0 High · 2 Medium · 1 Low · 0 Info (plus 3 architectural follow-through items)
- **PDF SHA-256:** `21d4cdc4705e727f5f4e536cfc8fb05c7cc2bd560577171eb152f213c67c6c21`
- **Full Report:** [PDF](../reports/2026/hackerbane-HACK-AR-2026-dowgo-permissioned-erc3643.pdf) · [HTML](../html/2026/hackerbane-HACK-AR-2026-dowgo-permissioned-erc3643.html) · [Web Edition on hackerbane.com](https://hackerbane.com/reports/hackerbane-HACK-AR-2026-dowgo-permissioned-erc3643.html)

## Key Technical Findings

- **HACK-DOWGO-01 (Medium, P1):** `TREXAllowlistChecker.checkAllowlist` checks `IdentityRegistry.isVerified(account)` and `LP_CLAIM_TOPIC` but omits ERC-3643 `token.paused()` and `token.isFrozen(account)`. Frozen users can still acquire T-REX via quote-to-TREX swaps settled to a separate verified recipient (`Actions.TAKE`), and frozen or paused pools allow one-sided quote-currency LP additions when `DeltaResolver._settle` returns early on zero T-REX delta.
- **HACK-DOWGO-02 (Medium, P2):** `probeLpClaim` invokes external `ITREXClaimIssuer.isClaimValid` via a high-level Solidity `try/catch` without an explicit per-issuer gas cap or bounded return-data copy, allowing an earlier broken or hostile trusted issuer to consume 63/64 of `LP_PROBE_GAS` (or trigger an OOG/return-bomb inside ABI decoding) and deny later healthy issuers.
- **HACK-DOWGO-03 (Low, P2):** Hardcoded `LP_PROBE_GAS = 200_000` is silently exhaustible in multi-issuer ONCHAINID deployments (~10+ proxies) or ERC-1271 smart-contract issuers (2-3 issuers), silently degrading legitimate LPs from `LIQUIDITY_ALLOWED` to `SWAP_ALLOWED`.
- **What Held Up:** Scratch-space `_staticAddress` and `_staticBool` assembly helpers block return bombs and dirty high bits, `LP_CLAIM_TOPIC == 0` reverts at construction, claim tuples are bound strictly to `(trustedIssuer, LP_CLAIM_TOPIC)`, and swap liveness remains isolated from LP probe failures.

## Related Security Audit Scopes

- [Smart contract audit](https://hackerbane.com/smart-contract-audit)
- [Solidity smart contract audit](https://hackerbane.com/languages/solidity)
- [DeFi security audit](https://hackerbane.com/defi-security-audit)

---

Published by **[Hackerbane](https://hackerbane.com)** · [Methodology](https://hackerbane.com/method) · [All Reports](https://hackerbane.com/reports) · [Request an Audit](https://hackerbane.com/request)
