# Quick Byte #13 — 400, 401, 403, 409 or 422?

`Backend` · Dec 17, 2026 · [Originally posted on LinkedIn](https://www.linkedin.com/feed/update/urn:li:share:7539237973389643777/)

<img src="image.jpg" alt="Card titled &quot;400, 401, 403, 409 or 422?&quot; (Pick the status code your API should return.) comparing: 400 (Bad Request): The request is malformed: broken JSON, wrong types; watch out: Not a catch-all for every error; 401 (Unauthorized): No valid credentials: missing or expired token; watch out: It means &quot;not signed in&quot;, not &quot;not allowed&quot;; 403 (Forbidden): Signed in, but not allowed to do this; watch out: Retrying with the same user won't help; 409 (Conflict): Clashes with the current state: stale version, duplicate; watch out: Tell the client how to resolve it; 422 (Unprocessable Content): Valid JSON that fails validation rules; watch out: Return the field errors so the UI can show them. Takeaway: Clear status codes let the frontend show the right message." width="540">

400, 401, 403, 409 or 422? Getting these right saves the frontend a lot of guessing.

Which one does your API overuse?

▶ YouTube: https://www.youtube.com/@hesham-gamal
🌐 Website: https://hesham-gamal.com

#API #Backend #WebDevelopment

---

[← All Quick Bytes](../README.md) · [Discuss on LinkedIn](https://www.linkedin.com/feed/update/urn:li:share:7539237973389643777/) · [hesham-gamal.com](https://hesham-gamal.com/#quick-bytes)
