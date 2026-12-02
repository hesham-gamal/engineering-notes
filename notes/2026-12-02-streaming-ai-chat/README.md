# Five things to get right in any LLM chat interface

`AI` · Dec 2, 2026 · [Originally posted on LinkedIn](https://www.linkedin.com/feed/update/urn:li:share:7533817282691530752/)

<img src="cover.jpg" alt="Card titled &quot;LLM chat, done right&quot; (Five things that matter beyond the model) listing Keep the model behind your server; Stream into one message; Set text direction per message; Treat citations as part of the answer; Design for a stream that fails halfway. Footer note: &quot;The experience people judge is built in the interface.&quot;" width="420">

Streaming an AI answer word by word looks simple in a demo. In a bilingual enterprise app, it's an architecture problem.

I built the React.js and Node.js layers of an AI-powered archive assistant for the Riyadh Economic Forum — chat, document search, and source-cited answers in Arabic and English.

Five things worth getting right in any LLM chat interface:

1. Keep the model behind your own server.
The browser talks to your Node.js layer, and that layer calls the LLM API and streams the response back. The API key never reaches the client, and this is where you enforce permissions: users should only get answers from documents they are allowed to see.

2. Stream into one message, not the whole list.
Append incoming chunks to the active message only. If chunks arrive faster than the screen refreshes, batch them per animation frame instead of re-rendering on every token.

3. Set text direction per message.
Arabic answers often contain English terms, product names, and numbers. Using dir="auto" on each message keeps mixed text readable instead of forcing one direction on the whole page.

4. Treat citations as part of the answer.
Showing the source document next to each answer is what lets people verify it — and verification is what builds trust in an internal AI tool.

5. Design for a stream that fails halfway.
Keep what already arrived, mark the answer as incomplete, and give the user a clear retry.

The model gets most of the attention. The experience people actually judge is built in the interface and the integration layer.

If you've built an LLM chat UI, which part took more effort than you expected — streaming, RTL, or permissions?

#React #NodeJS #AI #FrontendDevelopment #LLM

---

[← All notes](../../README.md) · [Discuss on LinkedIn](https://www.linkedin.com/feed/update/urn:li:share:7533817282691530752/) · [hesham-gamal.com](https://hesham-gamal.com)
