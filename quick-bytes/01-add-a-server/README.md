# Quick Byte #01 — Slow system? Add a server?

`Architecture` · Dec 3, 2026 · [Originally posted on LinkedIn](https://www.linkedin.com/feed/update/urn:li:share:7534179701615927296/)

<img src="image.jpg" alt="Two architecture diagrams. Top, in green: users, a load balancer and three stateless app servers in front of a database that has headroom; the bottleneck is the app tier, so adding servers helps. Bottom, in red: the same setup with five app servers all hitting one shared database, the chokepoint; adding servers adds pressure. Takeaway: find where the request spends its time first, then decide what to scale." width="540">

The system is slow. Should you add another server?

Sometimes that's exactly the fix. Sometimes it makes things worse.

If the app servers are the bottleneck (stateless, busy CPU) and the database has headroom, more servers behind the load balancer will help.

If every request waits on the same shared database, more servers just send it more traffic at once. The queue moves, it doesn't shrink.

Measure first. Find where a request actually spends its time, then scale that part.

What was the last bottleneck you found that wasn't where you expected?

#SoftwareArchitecture #Scalability #Performance

---

[← All Quick Bytes](../README.md) · [Discuss on LinkedIn](https://www.linkedin.com/feed/update/urn:li:share:7534179701615927296/) · [hesham-gamal.com](https://hesham-gamal.com/#quick-bytes)
