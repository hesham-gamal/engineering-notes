# Quick Byte #03 — Where does the HTML get built?

`Angular` · Dec 5, 2026 · [Originally posted on LinkedIn](https://www.linkedin.com/feed/update/urn:li:share:7534918974803922945/)

<img src="image.jpg" alt="Comparison card of four rendering strategies. CSR builds HTML in the browser, for apps behind a login; blank page until JavaScript loads. SSR builds on the server per request, for personalized pages that need SEO; server cost and slower first byte. SSG builds once at build time, for docs and marketing pages; only as fresh as the last build. ISR is static and regenerated later, for large catalogs; a Next.js feature where a visitor may briefly see an older page. Takeaway: most apps mix them, page by page." width="540">

CSR, SSR, SSG, ISR. Four acronyms, one question: where does the HTML get built?

- CSR: in the browser
- SSR: on the server, for every request
- SSG: once, at build time
- ISR: built statically, then regenerated in the background (Next.js)

You rarely need just one. A common split:
- Marketing pages and docs: SSG
- Public pages that change often: SSR
- The app behind the login: CSR

Angular and Next.js both let you choose the rendering mode per route.

How is your current project split?

#Angular #React #WebPerformance

---

[← All Quick Bytes](../README.md) · [Discuss on LinkedIn](https://www.linkedin.com/feed/update/urn:li:share:7534918974803922945/) · [hesham-gamal.com](https://hesham-gamal.com/#quick-bytes)
