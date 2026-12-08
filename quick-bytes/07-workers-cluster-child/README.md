# Quick Byte #07 — Workers, cluster or child process?

`Node.js` · Dec 8, 2026 · [Originally posted on LinkedIn](https://www.linkedin.com/feed/update/urn:li:share:7535976575813685248/)

<img src="image.jpg" alt="Comparison card of three Node.js options. worker_threads: threads in one process, for CPU-heavy JavaScript like parsing or hashing; not for I/O. cluster: one process per core, to use every CPU core for an HTTP server; no shared memory, keep state in Redis or a database. child_process: runs another program like ffmpeg or Python; costly to start, never build shell commands from user input. Takeaway: blocked by CPU, use threads; more cores, cluster; another program, child process." width="540">



---

[← All Quick Bytes](../README.md) · [Discuss on LinkedIn](https://www.linkedin.com/feed/update/urn:li:share:7535976575813685248/) · [hesham-gamal.com](https://hesham-gamal.com/#quick-bytes)
