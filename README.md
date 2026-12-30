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
</p>

## Two public projects

**[Offline goods receiving](https://github.com/jhonzito66/offline-receiving)** is a phone app for a warehouse dock with no signal. Each scan is saved on the phone first and stays pending until the server answers for it. If two phones scan the same box offline, the first one to sync wins, and the other one shows where the box was received.<br>
React Native (Expo), SQLite, Fastify, PostgreSQL, Docker. [Watch it, 17 seconds](https://github.com/jhonzito66/offline-receiving/blob/main/docs/media/offline-sync.gif)

**[Invoice review](https://github.com/jhonzito66/invoice-review)** is a web app where a language model reads a supplier invoice, plain code checks the sums, and a person decides. The model can never approve anything, and the database refuses to approve the same invoice twice.<br>
React, Fastify, PostgreSQL, Claude API, Docker. [Watch it, 20 seconds](https://github.com/jhonzito66/invoice-review/blob/main/docs/media/review.gif)

Both use invented data. The phone screens are from an iPhone simulator and an Android emulator. The sample answers in Invoice review were written by hand, and the one in the picture has a wrong total on purpose. That app has not run with a real model yet.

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

AI agents wrote most of the code in these two projects, and I directed them: I approved the idea, the spec and the design. A different agent reviewed most changes, and the checks ran again before each merge. Both repositories show what the reviews found and what the agents got wrong: [offline receiving](https://github.com/jhonzito66/offline-receiving/blob/main/docs/ai-workflow.md), [invoice review](https://github.com/jhonzito66/invoice-review/blob/main/docs/ai-workflow.md).
