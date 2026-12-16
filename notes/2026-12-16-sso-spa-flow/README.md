# SSO with Active Directory in an SPA

`Architecture` · Dec 16, 2026 · [Originally posted on LinkedIn](https://www.linkedin.com/feed/update/urn:li:ugcPost:7538875606386593792/)

<img src="cover.jpg" alt="Diagram titled &quot;SSO in an SPA, done safely&quot; showing three boxes — Browser (SPA), Backend-for-frontend, and Identity provider — connected by five numbered steps: 1, redirect with authorization code and PKCE; 2, return with a code; 3, the backend exchanges the code for tokens and keeps them, while the browser only holds a secure session cookie; 4, quiet refresh and keeping unsaved work when the session expires; 5, log out of both the app and the identity provider. A note says the implicit flow should not be used, per RFC 9700." width="420">

Single sign-on looks like one button. In an SPA it's a flow with five moving parts — and most of the bugs live in the last two.

Do your SPAs keep tokens in the browser, or behind a backend-for-frontend?

▶ YouTube: https://www.youtube.com/@hesham-gamal
🌐 Website: https://hesham-gamal.com

#WebSecurity #OAuth #Angular #SoftwareArchitecture

---

**Sources**

- <https://www.rfc-editor.org/rfc/rfc9700>
- <https://datatracker.ietf.org/doc/draft-ietf-oauth-browser-based-apps/>

---

[← All notes](../../README.md) · [Discuss on LinkedIn](https://www.linkedin.com/feed/update/urn:li:ugcPost:7538875606386593792/) · [hesham-gamal.com](https://hesham-gamal.com)
