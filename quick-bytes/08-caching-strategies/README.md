# Quick Byte #08 — Four caching strategies

`Architecture` · Dec 12, 2026 · [Originally posted on LinkedIn](https://www.linkedin.com/feed/update/urn:li:share:7537367213763100672/)

<img src="image.jpg" alt="Comparison card of four caching strategies. Cache-aside: the app fills the cache on a miss, for read-heavy data; stale until the TTL ends or it is invalidated. Write-through: write cache and database together, for data read right after writing; slower writes. Write-behind: write the cache now and the database later, for write-heavy workloads; writes can be lost if the cache fails. Stale-while-revalidate: serve the old copy and refresh in the background, for HTTP responses; someone sees the previous version once. Takeaway: pick by what hurts more, stale data, slow writes or lost writes." width="540">

"Just add a cache." Fine, but which kind?

Which one do you use the most?

▶ YouTube: https://www.youtube.com/@hesham-gamal
🌐 Website: https://hesham-gamal.com
📘 Facebook: https://www.facebook.com/heshamgamaldev

#SystemDesign #Caching #Backend

---

[← All Quick Bytes](../README.md) · [Discuss on LinkedIn](https://www.linkedin.com/feed/update/urn:li:share:7537367213763100672/) · [hesham-gamal.com](https://hesham-gamal.com/#quick-bytes)
