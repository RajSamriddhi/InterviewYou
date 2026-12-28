# AI context

A short briefing for an AI assistant joining this project. Read this first, then [AGENTS.md](AGENTS.md) for the rules.

## The project in brief

- **Problem:** students preparing for internships read about a topic, then forget it or get too nervous to explain it when asked.
- **Main result wanted:** confidence in interview questions.
- **First users:** BTech students, starting with Samriddhi's 2nd-year batchmates. Many prefer to study privately.
- **Owner and only developer:** Samriddhi, who must be able to understand and explain every part of the code.
- **Limits:** one month for V1, at least 3 hours a day, and ₹0 a month for hosting.

## Facts that are easy to get wrong

- V1 launches with **5 finished topics**. All 8 subjects and their topics are listed, and unfinished ones say "Coming soon".
- Students type or say their answer **before** the full answer appears. Spoken answers are not recorded or judged by the app.
- Samriddhi writes and pushes the code by hand to learn it. Explain each step and file. Do not ask for GitHub access.
- V1 has **no sign-in, no live AI and no group features**. Do not add them.
- The API **only reads** data. Content enters the database through the loading script.
- Lessons live in the website, not in the database.
- Student progress stays in the browser. The server stores nothing about students.
- A company name needs a source. Never invent a company, question, source or link.
- The "Teach me my way" prototype is a separate project. Do not treat its features as finished work here.
- In `docs/REQUIREMENTS.md`, **Suggested** items are not approved requirements.

## Where to look

- Current state and next task: [docs/PROGRESS.md](docs/PROGRESS.md)
- Requirement IDs, such as FR-04, and their checks: [docs/REQUIREMENTS.md](docs/REQUIREMENTS.md)
- Folders, routes and tables: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)
- Why something was chosen: [docs/DECISIONS.md](docs/DECISIONS.md)
