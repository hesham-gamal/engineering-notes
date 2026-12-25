# Quick Byte #19 — Where should the browser keep it?

`Frontend` · Dec 25, 2026 · [Originally posted on LinkedIn](https://www.linkedin.com/feed/update/urn:li:share:7542137104043143169/)

<img src="image.jpg" alt="Card titled &quot;Where should the browser keep it?&quot; (Four places to store data on the client.) comparing: Cookies (sent with every request): Session IDs, as HttpOnly + Secure + SameSite; watch out: Small (about 4 KB) and added to every request; localStorage (stays until cleared): Preferences: theme, language, last tab; watch out: Any script on the page can read it: never store tokens; sessionStorage (per tab): Temporary state for one tab: a form draft; watch out: Gone when the tab closes; IndexedDB (async, large, structured): Offline data, caches, files; watch out: More code; use a small wrapper library. Takeaway: Secrets in HttpOnly cookies. Preferences in localStorage." width="540">

Cookies, localStorage, sessionStorage or IndexedDB?

Where does your app keep its tokens?

▶ YouTube: https://www.youtube.com/@hesham-gamal
🌐 Website: https://hesham-gamal.com

#WebSecurity #JavaScript #Frontend

---

[← All Quick Bytes](../README.md) · [Discuss on LinkedIn](https://www.linkedin.com/feed/update/urn:li:share:7542137104043143169/) · [hesham-gamal.com](https://hesham-gamal.com/#quick-bytes)
