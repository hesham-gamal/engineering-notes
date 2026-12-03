# Building for Arabic & English #1

`Frontend` · Dec 3, 2026 · [Originally posted on LinkedIn](https://www.linkedin.com/feed/update/urn:li:share:7534256704780214272/)

<img src="cover.jpg" alt="Code comparison titled &quot;One stylesheet for Arabic and English&quot;. The left column, labelled &quot;Breaks in RTL&quot;, uses physical CSS properties: margin-left, padding-right, left and text-align left. The right column, labelled &quot;Works in both&quot;, uses logical properties: margin-inline-start, padding-inline-end, inset-inline-start and text-align start. A footer shows the html element with lang=&quot;ar&quot; and dir=&quot;rtl&quot;." width="420">

Building for Arabic & English, part 1: most RTL bugs come from CSS written for one direction.

Bilingual Arabic/English interfaces are a core part of the Saudi government and banking platforms I work on. The fixes that matter most are small, and almost all of them are CSS.

1. Set direction at the root.
Put lang and dir on the html element, driven by the active language: lang="ar" dir="rtl". Don't fake it with a CSS class on one container.

2. Use logical properties.
margin-inline-start instead of margin-left. padding-inline-end instead of padding-right. inset-inline-start instead of left. text-align: start instead of left. They follow the direction automatically, so one stylesheet serves both languages.

3. Mirror direction icons — only those.
Back and next arrows and chevrons should flip. Search, checkmarks, logos, and media play buttons should not.

4. Trust flexbox and grid.
They already follow the document direction. Adding row-reverse to "fix" RTL usually breaks LTR.

5. Keep numbers left-to-right.
IBANs, phone numbers, reference codes, and mixed Latin text inside Arabic sentences need dir="ltr" or the bdi element, or their characters get reordered.

Next in this series: a logical-properties cheat sheet, then numbers, dates, and the Hijri calendar with Intl.

What's the RTL bug you see most often in code reviews?

#RTL #CSS #Angular #FrontendDevelopment #Localization

---

[← All notes](../../README.md) · [Discuss on LinkedIn](https://www.linkedin.com/feed/update/urn:li:share:7534256704780214272/) · [hesham-gamal.com](https://hesham-gamal.com)
