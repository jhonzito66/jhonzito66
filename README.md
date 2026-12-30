# João Pedro Barbosa

**Full-stack software engineer: TypeScript, React, React Native, Node.js and PostgreSQL.**

I live in Goiânia, Brazil, and I am looking for a remote job. My working hours can overlap with teams in the US and Europe. [Message me on LinkedIn](https://www.linkedin.com/in/joaopedro-sb/).

For more than two years I have built systems that companies use for their daily work, in food processing, chemical manufacturing and agribusiness. At a meat plant, one system replaced paper records and typing invoices by hand. A person still checks and authorizes each invoice, and the plant floor keeps working without internet.

That code is private. The two projects below are public, deal with similar problems, and use invented data.

## [Offline goods receiving](https://github.com/jhonzito66/offline-receiving)

A phone app that receives boxes at a warehouse dock with no signal and syncs them later. The same box is never counted twice.

<a href="https://github.com/jhonzito66/offline-receiving"><img src="assets/offline-receiving.png" width="640" alt="Two screens of the same delivery. Before the sync, the phone is offline and three boxes are pending. After the sync, one box is rejected because it was already received in another delivery, and the app says to set it aside and tell a supervisor."></a>

- The phone saves each scan first. The scan stays pending until the server answers for it.
- If two phones scan the same box offline, the first one to sync wins. The other one shows where the box was received.
- The tests use a real PostgreSQL. They lose an answer, send the same scans again, and make the database fail in the middle of a batch.

Built with React Native (Expo), SQLite, Fastify, PostgreSQL and Docker. [Watch the app, 17 seconds](https://github.com/jhonzito66/offline-receiving/blob/main/docs/media/offline-sync.gif)

## [Invoice review](https://github.com/jhonzito66/invoice-review)

A web app where a language model reads a supplier invoice, plain code checks the sums, and a person decides. The model can never approve anything.

<a href="https://github.com/jhonzito66/invoice-review"><img src="assets/invoice-review.png" width="840" alt="An invoice form next to a creased photo of the invoice. The app reports one problem: the amounts add up to 170.64, but the total is 176.64. The photo shows 170.64."></a>

- The model only reads. It has no tools, and its answer has no field for a status.
- Each correction keeps the model's value, the person's value, the name and the time.
- PostgreSQL refuses two approved invoices with the same supplier and number, and any change to the history.

The sample answers were written by hand, and the one in this picture has a wrong total on purpose. The app has not run with a real model yet.

Built with React, Fastify, PostgreSQL, the Claude API and Docker. [Watch the app, 20 seconds](https://github.com/jhonzito66/invoice-review/blob/main/docs/media/review.gif)

## How I work with AI

AI agents wrote most of the code in these two projects, and I directed them. I approved the idea, the spec and the design. A different agent reviewed most changes, and the checks ran again before each merge.

Both repositories show what the reviews found and what the agents got wrong: [offline receiving](https://github.com/jhonzito66/offline-receiving/blob/main/docs/ai-workflow.md), [invoice review](https://github.com/jhonzito66/invoice-review/blob/main/docs/ai-workflow.md).

## Other tools I have used

Next.js, Flutter, Java and Spring Boot, Redis, PowerSync, Cloudflare, n8n and LLM agents.
