# HACK-AR-2026-MISTRAL-COMMON-IMAGE-URL — Mistral (`mistralai/mistral-common`)

- **Date:** 2026-09-21
- **Domain:** AI Tokenizer · Multimodal Image Loading
- **Reviewed Revision:** `f469a427` / merged `PR #308`
- **Findings Summary:** 0 Critical · 1 High · 1 Medium · 1 Low · 1 Info
- **Full Report:** [PDF](../reports/2026/hackerbane-HACK-AR-2026-mistral-common-image-url.pdf) · [Web Edition on hackerbane.com](https://hackerbane.com/reports/hackerbane-HACK-AR-2026-mistral-common-image-url.html)
- **Interactive Walkthrough:** [Mistral mistral-common case study](https://hackerbane.com/case-studies/mistral-common-image-url)

## Key Technical Findings

- Unbounded HTTP timeout in `download_image` (`requests.get()` without timeout) allowing a stalling remote server to hang tokenizer workers (High).
- Unhandled `IndexError` on malformed `data:image` URIs lacking a comma delimiter (Medium).
- Loose `startswith("file")` path matching and file descriptor leak — resolved in merged `PR #308`.

## Related Security Audit Scopes

- [Python and AI security audit](https://hackerbane.com/languages/python)
- [AI security audits](https://hackerbane.com/ai)
- [Secure code review](https://hackerbane.com/secure-code-review)

---

Published by **[Hackerbane](https://hackerbane.com)** — [Methodology](https://hackerbane.com/method) · [All Reports](https://hackerbane.com/reports) · [Request an Audit](https://hackerbane.com/request)
