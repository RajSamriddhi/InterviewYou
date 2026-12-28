# Interview prep app

Helps BTech students understand the topics tech interviews test, see which companies asked about them, and practise explaining the answer themselves.

"Interview prep app" is a working title. No final name has been chosen.

## Status

**The project foundation is in place. No app features exist yet.** The website shows one page that says whether the server is running. See [docs/PROGRESS.md](docs/PROGRESS.md).

A separate prototype, "Teach me my way", tested the idea earlier. It is not part of this codebase, but its content can be reused.

## What V1 will do

V1 launches with 5 finished topics. All 8 subjects and their topics are listed, and unfinished ones say "Coming soon". For each finished topic, V1 takes a student through one path:

1. **Learn** the topic through a real-world example, syntax, where to use it and why.
2. **See** which companies asked about it, with a source.
3. **Answer** by typing or saying it aloud, with hints if they ask.
4. **Get a rating**, see what they missed, then read the exact answer and how to explain it.
5. **Revise** with a short note.

DSA questions also link to LeetCode when the problem exists there.

## Technology

React with Vite, Express, Postgres on Neon, hosted on Vercel. All JavaScript. Reasons are in [docs/TECH_STACK.md](docs/TECH_STACK.md).

## Setup

You need [Node.js](https://nodejs.org/) 24.15 or later in the 24 series.

```sh
npm install
```

Run the app with two terminals:

```sh
npm run dev:server   # Express on http://localhost:3000
npm run dev:client   # website on http://localhost:5173
```

Open http://localhost:5173. The page should say "The server is running."

No `.env` file is needed yet. To change the server's port, copy `server/.env.example` to `server/.env`, and change the same port in `client/vite.config.js`.

## Checks

```sh
npm test               # all tests
npm run lint           # likely mistakes
npm run format:check   # code style; "npm run format" fixes it
npm run build          # final website files, in client/dist
```

These commands were run on Linux with Node.js 24.24.0 on 2026-12-27, and all of them worked.

## Documents

| Document | Answers |
| --- | --- |
| [AI_CONTEXT.md](AI_CONTEXT.md) | What should an AI assistant know first? |
| [AGENTS.md](AGENTS.md) | What rules must an AI assistant follow? |
| [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md) | What must the app do, and how do we know it works? |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | How do the parts fit together? |
| [docs/TECH_STACK.md](docs/TECH_STACK.md) | Which tools, which versions and why? |
| [docs/BEST_PRACTICES.md](docs/BEST_PRACTICES.md) | How do we write code and content? |
| [docs/DECISIONS.md](docs/DECISIONS.md) | What was decided, when and why? |
| [docs/ROADMAP.md](docs/ROADMAP.md) | What comes next, and in what order? |
| [docs/PROGRESS.md](docs/PROGRESS.md) | What is done right now? |
