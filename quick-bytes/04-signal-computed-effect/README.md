# Quick Byte #04 — signal, computed or effect?

`Angular` · Dec 6, 2026 · [Originally posted on LinkedIn](https://www.linkedin.com/feed/update/urn:li:share:7535266869474254850/)

<img src="image.jpg" alt="Comparison card of three Angular signal primitives. signal(): writable state for values your code sets; change it with set() or update(). computed(): derived and read-only, for totals, filters and flags; keep it pure. effect(): side effects for syncing with localStorage, logging or a chart library; not for copying one signal into another, use computed() or linkedSignal(). Takeaway: state in signal(), logic in computed(), the outside world in effect()." width="540">

signal(), computed() or effect()? A quick rule for Angular:

- signal(): state you set. The selected tab, a form value, data you loaded.
- computed(): anything you can calculate from other signals. Totals, filtered lists, "is the form valid". It's lazy and memoized.
- effect(): talking to the outside world. Saving to localStorage, logging, updating a chart library.

The most common mistake: using effect() to copy one signal into another. That's what computed() (or linkedSignal()) is for.

Which one do you reach for too often?

#Angular #Signals #Frontend

---

[← All Quick Bytes](../README.md) · [Discuss on LinkedIn](https://www.linkedin.com/feed/update/urn:li:share:7535266869474254850/) · [hesham-gamal.com](https://hesham-gamal.com/#quick-bytes)
