# Angular v22: three APIs now production-ready

`Frontend` · Nov 29, 2026 · [Originally posted on LinkedIn](https://www.linkedin.com/feed/update/urn:li:share:7532754220786188288/)

<img src="cover.jpg" alt="Card titled &quot;Angular v22: now production-ready&quot; listing three stable APIs — Signal Forms, resource and httpResource, and Angular Aria — with a short TypeScript example of httpResource loading a forecast for a city signal, and a footer noting the new @Service decorator and injectAsync." width="420">

Angular v20 reached the end of long-term support on November 28. If your team is still on it, the upgrade target is Angular v22 — and v22 is a good reason to move, not just a deadline.

The headline of v22 isn't a brand-new API. It's three APIs that are now stable and production-ready:

- Signal Forms — a forms API built on signals, with typed models and a declarative schema for validation.
- resource and httpResource — async data as signals, so the value, loading state, and errors live in one reactive model.
- Angular Aria — accessible UI patterns: you bring the styling, Angular handles keyboard and screen-reader behavior.

The enterprise banking and government services I work on are mostly forms, validation rules, and API data. For apps like that, this is the combination that matters: forms, data fetching, and accessibility on the same reactive model, with APIs you can now commit to.

Two smaller additions worth knowing:
- @Service — a shorter way to declare a root-provided service, replacing @Injectable with providedIn root for most cases.
- injectAsync — load a service only when it's first used, the same way we already lazy-load routes and components.

Before you upgrade:
- ng update moves one major version at a time, so plan v20 → v21 → v22.
- v22 requires TypeScript 6.0, and Node.js 22.22.3+, 24.15+, or 26.

Which one is your team adopting first — Signal Forms, httpResource, or Aria?

#Angular #TypeScript #FrontendDevelopment #WebDevelopment

---

**Sources**

- <https://blog.angular.dev/announcing-angular-v22-c52bb83a4664>
- <https://angular.dev/reference/releases>
- <https://angular.dev/reference/versions>

---

[← All notes](../../README.md) · [Discuss on LinkedIn](https://www.linkedin.com/feed/update/urn:li:share:7532754220786188288/) · [hesham-gamal.com](https://hesham-gamal.com)
