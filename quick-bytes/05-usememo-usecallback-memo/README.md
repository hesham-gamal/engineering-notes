# Quick Byte #05 — useMemo, useCallback or memo?

`React` · Dec 7, 2026 · [Originally posted on LinkedIn](https://www.linkedin.com/feed/update/urn:li:ugcPost:7535629491264679936/)

<img src="image.jpg" alt="Comparison card of three React memoization tools. useMemo caches a value, for slow calculations that would re-run on every render; measure first. useCallback caches a function, for callbacks passed to a memoized child or used in an effect; does nothing if the child re-renders anyway. memo skips a re-render for components that often get the same props; props are compared shallowly. Takeaway: React Compiler can add this memoization for you; check before adding it by hand." width="540">

useMemo, useCallback, memo. They sound alike, but they cache different things:

- useMemo caches a value: the result of a slow calculation.
- useCallback caches a function, so a memoized child (or an effect) sees the same reference.
- memo wraps a component and skips re-rendering when its props haven't changed.

They work together: useCallback only helps if the child is wrapped in memo.

And if your project uses React Compiler, it adds this memoization automatically. Measure before adding it by hand.

Do you still write these manually, or has the compiler taken over?

▶ More quick tips like this on my YouTube channel: https://www.youtube.com/@hesham-gamal

#React #JavaScript #Frontend

---

[← All Quick Bytes](../README.md) · [Discuss on LinkedIn](https://www.linkedin.com/feed/update/urn:li:ugcPost:7535629491264679936/) · [hesham-gamal.com](https://hesham-gamal.com/#quick-bytes)
