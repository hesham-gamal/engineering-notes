# Signal Forms in practice

`Frontend` · Dec 1, 2026 · [Originally posted on LinkedIn](https://www.linkedin.com/feed/update/urn:li:share:7533454917303177218/)

<img src="cover.jpg" alt="Side-by-side code comparison titled &quot;Same login form, two APIs&quot;. Left, Reactive Forms: a FormGroup with email and password FormControls using Validators.required and Validators.email, bound with formControl. Right, Signal Forms in Angular v22: a signal holding email and password, a form created from it with required and email rules that include custom messages, and inputs bound with the formField directive." width="420">

Signal Forms became stable in Angular v22. Here's what actually changes when you rebuild a familiar Reactive Form with it.

1. The model is a signal.
You start from plain data held in a signal — not a tree of FormGroup and FormControl objects. The form reads and writes that signal directly, so your model and your form can't drift apart.

2. Validation is a schema, in one place.
All the rules for a form live in one function, passed as the second argument when you create it: required, email, min, minLength, pattern — plus validate for custom rules and validateHttp for server-side checks. Conditional rules use the when option instead of adding and removing validators at runtime.

3. Field state is signals too.
touched, invalid, errors, and pending are all signals. They work naturally with computed and the built-in control flow, with no valueChanges subscriptions to manage.

4. One directive binds inputs.
Import FormField and bind each input to its field. Errors come back as objects with a kind and a message you defined in the schema.

5. Submission has a helper.
The submit function wraps your save action for the whole form.

For forms-heavy enterprise apps — the kind of banking and government services I work on — the biggest win is readability: the rules for a field sit next to each other instead of spread across constructors, subscriptions, and templates.

Reactive Forms still work, so there's no need for a big-bang rewrite. A new form is the easiest place to start.

Are you starting new forms with Signal Forms yet, or waiting a bit longer?

#Angular #SignalForms #TypeScript #FrontendDevelopment

---

**Sources**

- <https://blog.angular.dev/announcing-angular-v22-c52bb83a4664>
- <https://angular.dev/guide/forms/signals/overview>
- <https://angular.dev/guide/forms/signals/validation>

---

[← All notes](../../README.md) · [Discuss on LinkedIn](https://www.linkedin.com/feed/update/urn:li:share:7533454917303177218/) · [hesham-gamal.com](https://hesham-gamal.com)
