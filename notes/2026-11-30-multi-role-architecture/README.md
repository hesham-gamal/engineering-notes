# Frontend architecture for multi-role platforms

`Architecture` · Nov 30, 2026 · [Originally posted on LinkedIn](https://www.linkedin.com/feed/update/urn:li:share:7533093296622018560/)

<img src="cover.jpg" alt="Diagram of a multi-role frontend: an app shell with authentication, navigation and layout sits on top of three lazy-loaded feature areas — Admin, Client and Operations. All three use a shared layer of UI components, form controls, API clients and RTL/i18n utilities that has no role logic. A permissions service, loaded once from the backend at sign-in, feeds route guards and one show/hide directive, and a note says the backend authorizes every action." width="420">

Most enterprise platforms aren't one app. They're three or four apps sharing a login.

I've designed the frontend structure for multi-role platforms like Hourz — project and time tracking with client, resource, and admin roles — and Quizt, an education platform for admins, teachers, students, and parents. The key decision isn't a library choice. It's how to separate roles without duplicating everything.

A structure that holds up:

1. One shell, separate feature areas per role.
Each role gets its own lazy-loaded route area — admin, client, operations — so users only download the screens they can actually reach.

2. A shared layer that knows nothing about roles.
UI components, form controls, API clients, and formatting live in shared libraries. If a shared component checks the user's role, it's in the wrong place.

3. Permissions load once, from the backend.
Fetch them at sign-in, expose them through one service, and use route guards plus a single directive to show or hide actions. No role checks scattered through templates.

4. Same entity, different screens.
An admin and a client may both see a project, with different fields and actions. Share the data model and API layer; build separate screens instead of one component full of conditions.

5. The server still decides.
Hiding a button is UX, not security. Every action is authorized on the backend too.

Get these boundaries right early, and adding a new role later is a new feature area — not a refactor of every screen.

How do you structure role-based apps: one app with guards, or separate apps per role?

#Angular #FrontendArchitecture #SoftwareArchitecture #WebDevelopment

---

[← All notes](../../README.md) · [Discuss on LinkedIn](https://www.linkedin.com/feed/update/urn:li:share:7533093296622018560/) · [hesham-gamal.com](https://hesham-gamal.com)
