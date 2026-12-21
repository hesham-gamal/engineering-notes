# Quick Byte #16 — Effect, layout effect or neither?

`React` · Dec 21, 2026 · [Originally posted on LinkedIn](https://www.linkedin.com/feed/update/urn:li:share:7540687525502185472/)

<img src="image.jpg" alt="Card titled &quot;Effect, layout effect or neither?&quot; (Where React logic should actually go.) comparing: During render (just calculate it): Values derived from props or state; watch out: Copying them into state with an effect causes extra renders; Event handler (onClick, onSubmit): Anything caused by a specific user action; watch out: Moving it into an effect makes it run at the wrong times; useEffect (after the screen updates): Syncing with outside systems: subscriptions, widgets, sockets; watch out: Return a cleanup function; useLayoutEffect (before the browser paints): Measuring layout, like positioning a tooltip; watch out: It blocks painting; use it rarely. Takeaway: If nothing outside React is involved, you probably don't need an effect." width="540">

A lot of React bugs start with an effect that didn't need to exist. Before writing useEffect, ask 👇

Which effect did you delete last?

▶ YouTube: https://www.youtube.com/@hesham-gamal
🌐 Website: https://hesham-gamal.com

#React #JavaScript #Frontend

---

[← All Quick Bytes](../README.md) · [Discuss on LinkedIn](https://www.linkedin.com/feed/update/urn:li:share:7540687525502185472/) · [hesham-gamal.com](https://hesham-gamal.com/#quick-bytes)
