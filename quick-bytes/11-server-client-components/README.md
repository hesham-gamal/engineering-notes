# Quick Byte #11 — Server or Client Component?

`React` · Dec 14, 2026 · [Originally posted on LinkedIn](https://www.linkedin.com/feed/update/urn:li:ugcPost:7538150831242747904/)

<img src="image.jpg" alt="Comparison card of React server and client pieces. Server Component renders on the server, for fetching data and keeping secrets off the client; no state, effects or browser APIs. Client Component, marked use client, for state, event handlers and browser APIs; everything it imports ships to the browser. Server Function, marked use server, for form submits and mutations; it is a public endpoint, so validate input and check permissions. Takeaway: server by default, add use client only where the page needs to be interactive." width="540">

In modern React (Next.js App Router, for example), every component runs somewhere. Knowing where saves a lot of bugs 👇

Where do you put your "use client" boundary?

▶ YouTube: https://www.youtube.com/@hesham-gamal
🌐 Website: https://hesham-gamal.com

#React #NextJS #Frontend

---

[← All Quick Bytes](../README.md) · [Discuss on LinkedIn](https://www.linkedin.com/feed/update/urn:li:ugcPost:7538150831242747904/) · [hesham-gamal.com](https://hesham-gamal.com/#quick-bytes)
