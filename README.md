<picture>
<source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/banner-phone-dark.png">
<source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
<source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: light) and (max-width: 600px)" srcset="assets/banner-phone-light.png">
<source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: light)" srcset="assets/banner-light.png">
<source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/banner-phone-dark.svg">
<source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
<source media="(prefers-color-scheme: light) and (max-width: 600px)" srcset="assets/banner-phone-light.svg">
<source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
<img src="assets/banner-light.png" width="880" alt="João Pedro Barbosa, full-stack engineer, open to remote work.">
</picture>

# João Pedro Barbosa

**I am a full-stack software engineer: TypeScript, React, React Native, Node.js and PostgreSQL.**<br>
I live in Goiânia, Brazil, and I am looking for a remote job. My working hours can overlap with teams in the US and Europe. **[Message me on LinkedIn](https://www.linkedin.com/in/joaopedro-sb/)**

<p>
<a href="https://github.com/jhonzito66/offline-receiving"><picture><source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/offline-receiving-dark.png"><source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: light)" srcset="assets/offline-receiving-light.png"><source media="(prefers-color-scheme: dark)" srcset="assets/offline-receiving-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/offline-receiving-light.svg"><img src="assets/offline-receiving-light.png" width="412" alt="Offline goods receiving. Two phones scan the same box. It is counted once. Three app screens for BOX-000104. 21:28, iPhone: saved, pending. 21:39, Android: saved, synced. 21:40, iPhone: 1 of 6 received, 1 rejected."></picture></a>
<a href="https://github.com/jhonzito66/invoice-review"><picture><source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/invoice-review-dark.png"><source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: light)" srcset="assets/invoice-review-light.png"><source media="(prefers-color-scheme: dark)" srcset="assets/invoice-review-dark.svg"><source media="(prefers-color-scheme: light)" srcset="assets/invoice-review-light.svg"><img src="assets/invoice-review-light.png" width="412" alt="Invoice review. AI reads the invoice, code checks the sums, a person decides. The photo of the invoice shows a total of 170.64. The app has 176.64 and warns that the amounts add up to 170.64."></picture></a>
<a href="https://github.com/jhonzito66/docs-answers"><picture><source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/docs-answers-phone-dark.png"><source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: dark)" srcset="assets/docs-answers-dark.png"><source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: light) and (max-width: 600px)" srcset="assets/docs-answers-phone-light.png"><source media="(prefers-reduced-motion: reduce) and (prefers-color-scheme: light)" srcset="assets/docs-answers-light.png"><source media="(prefers-color-scheme: dark) and (max-width: 600px)" srcset="assets/docs-answers-phone-dark.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/docs-answers-dark.svg"><source media="(prefers-color-scheme: light) and (max-width: 600px)" srcset="assets/docs-answers-phone-light.svg"><source media="(prefers-color-scheme: light)" srcset="assets/docs-answers-light.svg"><img src="assets/docs-answers-light.png" width="828" alt="Docs Answers. Ask your documents. See the exact line. The question is: Does async work continue after handlerTimeout fires? A green ribbon joins the best passage to its place in the open document, where the words async work continues are marked."></picture></a>
</p>

## Three public projects

**[Offline goods receiving](https://github.com/jhonzito66/offline-receiving)** is a phone app for a warehouse dock with no signal. Each scan is saved on the phone first and stays pending until the server answers for it. If two phones scan the same box offline, the first one to sync wins, and the other one shows where the box was received.<br>
React Native (Expo), SQLite, Fastify, PostgreSQL, Docker. [Watch it, 17 seconds](https://github.com/jhonzito66/offline-receiving/blob/main/docs/media/offline-sync.gif)

**[Invoice review](https://github.com/jhonzito66/invoice-review)** is a web app where a language model reads a supplier invoice, plain code checks the sums, and a person decides. The model can never approve anything, and the database refuses to approve the same invoice twice.<br>
React, Fastify, PostgreSQL, Claude API, Docker. [Watch it, 20 seconds](https://github.com/jhonzito66/invoice-review/blob/main/docs/media/review.gif)

**[Docs Answers](https://github.com/jhonzito66/docs-answers)** finds the passages that fit your question and marks them in their document. With an API key, Claude can write an answer from them, and code shows a quote only if it is really in the document. The search is measured on 40 test questions, and the project page shows where it fails: the default one found the right passage for 19.<br>
React, Fastify, PostgreSQL with pgvector, Claude API, Docker. [Watch it, 16 seconds](https://github.com/jhonzito66/docs-answers/blob/main/docs/media/passages.gif)

The first two use invented data, and Docs Answers uses the public Fastify documentation. The phone screens are from an iPhone simulator and an Android emulator. The sample answers in Invoice review were written by hand, and the one in the picture has a wrong total on purpose. Invoice review and Docs Answers have not run with a real Claude model yet, so their answers are not measured.

## What I have built at work

For more than two years I have built systems that companies use for their daily work, in food processing, chemical manufacturing and agribusiness. That code is private.

At a meat plant, one system replaced paper records and typing invoices by hand. A person still checks and authorizes each invoice, and the plant floor keeps working without internet.

## Tools I have used

- **Web and APIs:** TypeScript, React, Next.js, Node.js, Fastify
- **Mobile and offline:** React Native (Expo), SQLite, PowerSync, Flutter
- **Data and delivery:** PostgreSQL, Redis, Docker, GitHub Actions, Cloudflare
- **AI and automation:** Claude API, LLM agents, n8n
- **Other back end:** Java and Spring Boot

## How I work with AI

AI agents wrote most of the code in these three projects, and I directed them: I approved the idea, the spec and the design. A different agent reviewed most changes, and the checks ran again before each merge. All three repositories show what the reviews found and what the agents got wrong: [offline receiving](https://github.com/jhonzito66/offline-receiving/blob/main/docs/ai-workflow.md), [invoice review](https://github.com/jhonzito66/invoice-review/blob/main/docs/ai-workflow.md), [docs answers](https://github.com/jhonzito66/docs-answers/blob/main/docs/ai-workflow.md).
