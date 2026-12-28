# HACK-AR-2026-VLLM-TRANSLATION-FILE — vLLM (`vllm-project/vllm`)

- **Date:** 2026-09-07
- **Domain:** Inference API · Request Validation
- **Reviewed Revision:** Merged `PR #55618`
- **Findings Summary:** 0 Critical · 0 High · 1 Medium · 0 Low · 0 Info
- **Full Report:** [PDF](../reports/2026/hackerbane-HACK-AR-2026-vllm-translation-file.pdf) · [Web Edition on hackerbane.com](https://hackerbane.com/reports/hackerbane-HACK-AR-2026-vllm-translation-file.html)
- **Interactive Walkthrough:** [vLLM audio translation case study](https://hackerbane.com/case-studies/vllm-audio-translation)

## Key Technical Findings

- Sibling-endpoint validation drift between `/audio/transcriptions` and `/audio/translations`.
- `TranslationRequest` accepted a bare filename string where `TranscriptionRequest` enforced HTTP 422 rejection.
- Fixed and merged in `PR #55618` with regression test coverage.

## Related Security Audit Scopes

- [Python and AI security audit](https://hackerbane.com/languages/python)
- [AI security audits](https://hackerbane.com/ai)
- [Secure code review](https://hackerbane.com/secure-code-review)

---

Published by **[Hackerbane](https://hackerbane.com)** — [Methodology](https://hackerbane.com/method) · [All Reports](https://hackerbane.com/reports) · [Request an Audit](https://hackerbane.com/request)
